# Error Handling 
Fault Tolerant systems

> Errors are not exceptional, they are _inevitable_

### backend Errors

(1) Logic Errors

App runs but produces wrong results. Hardest to detect. Can silently drain money for weeks.

(2) Database Errors

Connection failures, deadlocks, constraint violations, malformed SQL. Can bring the whole app down.

(3) External Service Errors

Third-party APIs (payment, email, auth) time out, rate-limit, or go offline. You have no control.

(4) Input Validation Errors

Users send bad, missing, or out-of-range data. Easiest to handle, if your validation layer is robust.

(5) Configuration Errors

Missing env vars, wrong credentials on deploy. Surface at startup, not at runtime, if you do it right.



# Error Handling
#### Proactive : Health checks
![[Pasted image 20261223120914.png]]


### What to Check

- **Database**: run a lightweight representative query. Track query time; if it jumps from 50ms to 4s, something is wrong before users notice.
- **External services**: payment processors: run periodic test transactions; email: send to an internal address; auth: generate and validate a test token.
- **Configuration**: verify all required env vars are loaded and non-empty at startup.
- **Cache warmup**: ensure critical caches (session store, product catalogue) are populated before serving traffic.### What to Check

- **Database**: run a lightweight representative query. Track query time; if it jumps from 50ms to 4s, something is wrong before users notice.
- **External services**: payment processors: run periodic test transactions; email: send to an internal address; auth: generate and validate a test token.
- **Configuration**: verify all required env vars are loaded and non-empty at startup.
- **Cache warmup**: ensure critical caches (session store, product catalogue) are populated before serving traffic.



