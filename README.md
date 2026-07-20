# Contribution 1: Unhandled JSON Parse Crashes in CouchDB Response Handler

**Contribution Number:** 1 
**Student:** Mohamed Taha 
**Issue:** Direct PR
**Status:** Phase I In Progress

---

## Why I Chose This Issue

I chose this issue because it focuses on a practical reliability problem in backend systems: handling unexpected input and preventing failures caused by unhandled errors. I’m interested in improving the robustness of APIs and learning more about how streaming responses, proxy handlers, and error propagation work in Node.js applications. This issue stood out to me because the fix is straightforward, but it addresses an important user-facing problem where a small oversight can cause requests to fail without a clear response.
# Contribution [#]: [Issue Title]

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

Commit showing reproduction: To be added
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
- **Key commits:** To be added
- **Approach decisions:** Use minimal changes that only affect error handling.
Preserve all successful execution paths.
Return 502 Bad Gateway for upstream parsing failures while treating infodoc recording as best-effort.

---

## Pull Request

**PR Link:** [GitHub PR URL when submitted]

**PR Description:** [Draft or final PR description - much of the content above can be adapted]

**Maintainer Feedback:**
- [Date]: [Summary of feedback received]
- [Date]: [How you addressed it]

**Status:** [Awaiting review / Iterating / Approved / Merged]

---

## Learnings & Reflections

### Technical Skills Gained

[What you learned technically]

### Challenges Overcome

[What was hard and how you solved it]

### What I'd Do Differently Next Time

[Reflection on your process]

---

## Resources Used

- [Link to helpful documentation]
- [Tutorial or Stack Overflow post that helped]
- [GitHub issues or discussions that helped]
