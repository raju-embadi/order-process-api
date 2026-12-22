# Order Process API (MuleSoft)

Process API in a three-layer order integration (System, Process, Experience).
Mock data only. No real client or company data.

## Role
Calls the Order System API, applies simple business rules, and returns
the result to the Experience API.

- GET /process/orders calls the System API and adds isHighValue (total over 40)
- The same correlation ID appears in both layers' logs, on success and on error
- A down System API returns 503 with JSON and no host or port (before: a plain-text 500 with an internal URL)
- A downstream 400 returns 400 (before: 500)
- A downstream 429 returns 429 with a JSON body: error, message and correlationId
- ?status=SHIPPED filters correctly (a bug fix: the parameters had been sent as a GET body)

## Status
- [x] GET /process/orders calls the System API
- [x] Error mapping: 503 (connectivity), 400, 429 and 500 (catch-all)
- [ ] Error mapping: 404 and timeout
- [x] Correlation ID logged and compared across layers
- [x] MUnit tests with a mocked System API (3 tests: mocked response, 503, 429)
- [x] End-to-end 429 test, including a real gateway rate limit
- [x] Sends client credentials to the System API from runtime properties

## Calling the System API
The System API instance is protected by a Client ID Enforcement policy, so every
call needs credentials. This app reads them from two runtime properties and sends
them as the headers `client_id` and `client_secret`:

- `system.clientId`
- `system.clientSecret`

They have no default value, so the app fails to deploy if one is missing
("Couldn't find configuration property value"). Supply them in the Run
Configuration VM arguments, for example
`-M-Dsystem.clientId=<id> -M-Dsystem.clientSecret=<secret>`. Never commit them.

A call with missing or wrong credentials is rejected by the gateway with a 401.
This API does not map that error yet, so the caller gets a generic 500 with a
correlationId. The details are in the log.

## How to run
1. Start the Order System API (port 8081), with its API instance running
2. Set the two properties above in the run configuration used to start this app
3. Run this project in Anypoint Studio (port 8082)
4. Call http://localhost:8082/process/orders

The System API host and port come from `src/main/resources/config.yaml`
(localhost and 8081).

To run the tests, right-click the `src/test/munit` folder > Run As > MUnit.
The suite defines fake credentials, so the tests need nothing else.