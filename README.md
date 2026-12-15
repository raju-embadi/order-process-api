# Order Process API (MuleSoft)

Process API in a three-layer order integration (System, Process, Experience).
Mock data only. No real client or company data.

## Role
Calls the Order System API, applies simple business rules, and returns
the result to the Experience API.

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