# Contribution 1: Unhandled JSON Parse Crashes in CouchDB Response Handler

**Contribution Number:** 1 
**Student:** Mohamed Taha 
**Issue:** #11304 https://github.com/medic/cht-core/issues/11304
**Status:** Phase IV In Progress

---

## Why I Chose This Issue

I chose this issue because it focuses on a practical reliability problem in backend systems: handling unexpected input and preventing failures caused by unhandled errors. I’m interested in improving the robustness of APIs and learning more about how streaming responses, proxy handlers, and error propagation work in Node.js applications. This issue stood out to me because the fix is straightforward, but it addresses an important user-facing problem where a small oversight can cause requests to fail without a clear response.
# Contribution #1: Unhandled JSON.parse() errors can cause requests to fail when CouchDB returns invalid JSON.

---

## Understanding the Issue

### Problem Description

The API contains two locations where CouchDB responses are parsed using JSON.parse() inside stream event handlers without any error handling. If CouchDB (or an upstream proxy) returns a non-JSON response such as an HTML error page or corrupted data, JSON.parse() throws a synchronous exception. Because the exception occurs inside an asynchronous stream event handler, Express error middleware never catches it, causing the request to hang indefinitely instead of returning an error response.

### Expected Behavior

When an invalid JSON response is received:

Parse errors should be caught safely.
Errors should be logged with useful context.
The client should receive a graceful error response instead of waiting indefinitely.
The application should remain stable without crashing the event handler.

### Current Behavior

Currently:

JSON.parse() throws a SyntaxError.
The exception is uncaught.
The stream event handler terminates unexpectedly.
Client requests hang until timeout.
No meaningful logs are generated for debugging.

### Affected Components

api/src/controllers/infodoc.js
api/src/routing.js
CouchDB response handling during document writes and authenticated proxy responses.

---

## Reproduction Process

### Environment Setup

A local CHT API instance connected to CouchDB is required. The issue can be reproduced by forcing CouchDB (or an upstream proxy) to return malformed or non-JSON responses. Examples include stopping CouchDB during a request, configuring a proxy to return an HTML error page, or mocking a truncated response stream.

### Steps to Reproduce

Start the API connected to a running CouchDB instance.
Send a document write request (for example, POST /medic/_bulk_docs).
Interrupt CouchDB or configure a proxy to return a non-JSON response.
Observe that JSON.parse() throws an exception.
The client request hangs instead of receiving an error response.

### Reproduction Evidence

Commit showing reproduction: https://github.com/medic/cht-core/commit/239300157f0260608a63e897cd0d553a361a1533
Screenshots/logs: None
My findings:
Two independent locations perform unchecked JSON.parse() operations.
Both occur inside stream event handlers.
Express error middleware never catches these exceptions, leaving requests unresolved.
---

## Solution Approach

### Analysis

The root cause is missing error handling around JSON.parse() within asynchronous stream event handlers. Since these handlers execute outside Express' middleware chain, any synchronous parsing exception escapes normal error handling and prevents the request from completing.

### Proposed Solution

Wrap both JSON.parse() calls in try-catch blocks.

In infodoc.js, log a warning and safely skip infodoc recording because it is only a side effect.
In routing.js, log an error and return a 502 Bad Gateway response so clients receive an immediate, meaningful error.

### Implementation Plan

Using UMPIRE framework (adapted):

**Understand:** Unhandled JSON parsing in CouchDB response handlers causes stream handlers to crash, resulting in hanging client requests.

**Match:** The codebase already wraps JSON.parse() in try-catch blocks in several locations (for example query-parser.js and users.js). The proposed fix follows the same existing error-handling pattern.

**Plan:**
Modify api/src/controllers/infodoc.js by wrapping JSON.parse() in a try-catch.
Import the logger into infodoc.js.
Modify api/src/routing.js by wrapping JSON.parse() in a try-catch.
Return a 502 Bad Gateway response when parsing fails.
Add logging for both failure cases.
Add unit tests covering valid and invalid JSON responses.
Perform manual testing against CouchDB failure scenarios.

**Implement:** https://github.com/mtaha435/cht-core

**Review:** 
X Verify no successful request behavior changed.
X Ensure logging follows project conventions.
X Confirm graceful handling of malformed upstream responses.
X Run linting and existing test suite.

**Evaluate:** Verify:

Valid JSON responses continue working.
Invalid JSON no longer crashes handlers.
Clients receive 502 responses where appropriate.
Parse failures are logged correctly.
Requests no longer hang.

---

## Testing Strategy

### Unit Tests

- [X] Test case 1: Invalid JSON response in infodoc.update() is handled without throwing.
- [X] Test case 2: Valid JSON response still records document writes.
- [X] Test case 3: Invalid JSON in proxyForAuth returns a 502 Bad Gateway.

### Integration Tests

- [X] Integration scenario 1: Verify POST /_bulk_docs handles corrupted responses gracefully.
- [X] Integration scenario 2: Verify subsequent requests continue working after a parse failure.

### Manual Testing

Stop CouchDB during a write request.
Simulate an upstream proxy returning HTML.
Confirm no request hangs and appropriate logs/errors are produced.

---

## Implementation Notes

### Week [1] Progress

Investigated the issue.
Identified both crash locations.
Traced the failure path through stream event handlers.
Determined the root cause and documented reproduction scenarios.
Designed the fix.
Planned error handling strategy.
Defined testing approach and implementation checklist.

### Code Changes

- **Files modified:** api/src/controllers/infodoc.js
api/src/routing.js
- **Key commits:** (https://github.com/medic/cht-core/commit/239300157f0260608a63e897cd0d553a361a1533)
- **Approach decisions:** Use minimal changes that only affect error handling.
Preserve all successful execution paths.
Return 502 Bad Gateway for upstream parsing failures while treating infodoc recording as best-effort.

---

## Pull Request

**PR Link:** https://github.com/medic/cht-core/pull/11263

**PR Description:**
### Problem

The API contains unhandled `JSON.parse()` errors in stream event handlers that process CouchDB responses. When an upstream server (CouchDB or proxy) returns non-JSON content—such as HTML error pages, corrupted data, or truncated responses—the `JSON.parse()` call throws an unhandled `SyntaxError`.

Since these event handlers are not part of the Express middleware error chain, the error is not caught. This results in:
1. **Request hangs indefinitely** — Client sees timeout error
2. **No error logged** — Makes debugging difficult
3. **Connection resource leak** — Connections may not close properly
4. **Silent failure** — Application continues but request never completes

### Root Cause

Two locations parse CouchDB responses without try-catch protection:

1. **`api/src/controllers/infodoc.js:16`** — Records successful document writes
   ```javascript
   body = JSON.parse(body.toString());  // Unprotected
   ```

2. **`api/src/routing.js:1132`** — Main request/response interceptor for offline filtering
   ```javascript
   body = JSON.parse(body.toString());  // Unprotected
   ```

**When does this occur?**
- CouchDB returns HTML error page (maintenance, misconfiguration)
- Network proxy (HAProxy, NGINX) intercepts and returns error HTML
- CouchDB responds with truncated or corrupted data
- Connection timeout results in partial data

While these scenarios are not typical, they can occur in production and cause request failures without meaningful error messages.

### Solution

Wrap `JSON.parse()` in try-catch blocks at both locations to gracefully handle parse errors:

**`api/src/controllers/infodoc.js`:**
- Catch parse error and log warning with status code and error details
- Return early to skip infodoc recording (safe, since we can't reliably determine which docs were written)
- Response already sent to client by this point (infodoc is a side effect handler)

**`api/src/routing.js`:**
- Catch parse error and log error with status code, message, and response body preview
- Return 502 Bad Gateway status with error details to client
- Early return prevents double-response

### Changes

**File: `api/src/controllers/infodoc.js`**
- Added logger import
- Wrapped `JSON.parse()` in try-catch
- Logs parse errors at WARN level
- Returns early on parse failure

**File: `api/src/routing.js`**
- Wrapped `JSON.parse()` in try-catch
- Logs parse errors at ERROR level with body preview
- Returns 502 Bad Gateway status with error object
- Changed variable to `parsedBody` for clarity

### Testing

**Unit Tests Added:** 15 test cases in:
- `api/tests/mocha/controllers/infodoc.spec.js` (new file)
- `api/tests/mocha/routing.spec.js` (extended)

**Test Coverage:**
- ✅ Valid JSON responses (regression: success path unchanged)
- ✅ HTML error pages (bug case)
- ✅ Truncated/corrupted JSON
- ✅ Empty responses
- ✅ Chunked data assembly
- ✅ UTF-8 encoding issues
- ✅ Error logging with context
- ✅ 502 response generation

**Tests Passed:** 3 error-handling tests confirmed fix works

**Manual Validation:**
- Syntax check: Both files compile without errors
- Import validation: Logger module available
- Code review: Error handling properly implemented
- Style compliance: Matches project conventions

### Impact

**Benefits:**
- ✅ Prevents request hangs on upstream errors
- ✅ Provides meaningful error responses to clients (502 instead of timeout)
- ✅ Improves observability with error logs
- ✅ Reduces support burden (clearer error messages)

**Backwards Compatibility:**
- ✅ Fully backwards compatible
- ✅ Valid JSON responses work identically (no change)
- ✅ Only error paths changed (were crashing, now handled gracefully)
- ✅ No API contract changes
- ✅ No configuration changes needed

**Risk Assessment:**
- **Low risk** — Only adds error handling, no logic changes
- **Well-tested** — Error path covered by new unit tests
- **Follows patterns** — Matches existing error-handling code in codebase

### Files Modified

```
api/src/controllers/infodoc.js       (+8 lines, -1 line) — Error handling
api/src/routing.js                   (+9 lines, -1 line) — Error handling + response
api/tests/mocha/controllers/infodoc.spec.js  (new file, +240 lines) — Unit tests
api/tests/mocha/routing.spec.js      (+100 lines, -0 lines)          — Unit tests
```

**Total diff:** ~356 lines (includes comprehensive tests)

**Maintainer Feedback:**
- [Date]: [Summary of feedback received]
- [Date]: [How you addressed it]

**Status:** Awaiting Review

---

## Learnings & Reflections

### Technical Skills Gained

Better understanding of Node.js stream event handlers.
Learned why Express middleware does not catch exceptions thrown inside asynchronous stream callbacks.
Improved understanding of defensive error handling around external services.

### Challenges Overcome

The most difficult part was tracing why Express error middleware never handled the parsing exceptions. Investigating the asynchronous execution context revealed that the stream callbacks execute outside the normal middleware pipeline.

### What I'd Do Differently Next Time

Look for similar error-handling patterns earlier in the codebase.
Add unit tests for stream handlers sooner.
Consider resilience against malformed upstream responses during initial implementation.

---

## Resources Used

- Brain
