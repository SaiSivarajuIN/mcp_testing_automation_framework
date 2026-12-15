# Claude Desktop test execution prompts

Run each case independently. Discover available MCP tools before execution. Record actual evidence, never infer PASS. Mark unavailable tools or data BLOCKED. Do not use real customer data or mutate the database.

- UI-01: Using Playwright, navigate to https://rahulshettyacademy.com/AutomationPractice/ and verify a nonempty page title. Capture actual title. and close the browser
- API-01: Using REST API MCP, GET /AutomationPractice/ and verify HTTP 200. This is an HTTP smoke check, not a JSON contract test. Mark BLOCKED if the tool cannot handle HTML.
- DB-01: Using MySQL MCP, execute SELECT 1 AS result and verify result equals 1.
- XL-01: Using Excel MCP, read the local workbook created from test-data/test_cases.csv and verify headers id, layer, scenario, expected. Mark BLOCKED if workbook is absent.
- FS-01: Using filesystem MCP, read test-data/test_cases.csv and verify five unique case IDs.

Write reports/run.md using the template in docs/report-template.md. Include tool evidence, expected and actual results, and PASS/FAIL/BLOCKED per case. Ask before any external write or destructive operation.
