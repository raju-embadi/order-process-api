# Order Process API (MuleSoft)

Process API in a three-layer order integration (System, Process, Experience).
Mock data only. No real client or company data.

## Role
Calls the Order System API, applies simple business rules, and returns
the result to the Experience API.
GET /process/orders calls the System API and adds isHighValue
The same correlation ID appears in both layers' logs, on success and on error
A down System API returns 503 with JSON and no host or port (before: a plain-text 500 with an internal URL)
A downstream 400 returns 400 (before: 500)
?status=SHIPPED filters correctly (a bug fix: the parameters had been sent as a GET body)
Verified: call to the System API, isHighValue, matching correlation IDs on success and error, 503 and 400 mapping with the before and after behavior, and the ?status=SHIPPED filter fix.

## Status
- [ ] GET /process/orders calls the System API
- [ ] Error mapping: 429, 404, timeout, connectivity, 500
- [ ] Correlation ID logged and compared across layers
- [ ] MUnit tests with a mocked System API
- [ ] End-to-end 429 test

## How to run
1. Start the Order System API (port 8081)
2. Run this project in Anypoint Studio (port 8082)
3. Call http://localhost:8082/process/orders