# MCP Testing Automation Framework

A QA portfolio starter integrating Claude Desktop with Playwright, REST API, MySQL, Excel and filesystem MCP servers. This is a client-orchestrated framework, not a new MCP server implementation.

## Setup (Windows)

1. Install Claude Desktop, Node.js/npm, Python, uv and MySQL. Install the MySQL MCP server used in your existing setup and locate its project directory or retain your working command locally.
2. Back up `%APPDATA%/Claude/claude_desktop_config.json`. Merge the `mcpServers` entries from `config/claude_desktop_config.example.json` into your local config as needed. Replace path placeholders and the database password. Use a least-privilege read-only database account. Never commit your actual config.
3. Open `test-data/test_cases.csv` in Excel and save a local copy as `test-data/test_cases.xlsx` for the Excel case.
4. Restart Claude Desktop and verify all five servers connect. If a package or tool is unavailable, consult its documentation. Package versions are not pinned; review them before running.
5. Paste `prompts/test-suite.md` into Claude Desktop. Confirm tool permissions and inspect the resulting evidence. Reports are saved locally under `reports/`.

## Run tests

Live cases are prompt-driven and require local services. Paste `prompts/test-suite.md` into Claude Desktop and review the execution evidence. The API case is a public HTTP smoke test; extend with authorized JSON endpoints and schemas when available.

Make sure the filesystem MCP server has access to your extracted project folder. For example, if you extracted it to `D:\Projects`, update the filesystem entry to:

```json
"filesystem": {
  "command": "cmd",
  "args": [
    "/c",
    "npx",
    "-y",
    "@modelcontextprotocol/server-filesystem",
    "D:\\Projects\\mcp-testing-automation-framework"
  ]
}
```

Replace the example path with your actual project folder path.

## Execute the entire test suite

Instead of running individual tests, you can run the entire test suite using this single prompt in Claude Desktop.

```text
Act as a Senior QA Automation Engineer.

1. Access the mcp-testing-automation-framework project using Filesystem MCP.
2. Read prompts/test-suite.md.
3. Execute all five test cases using the respective MCP servers.
4. Compare expected results with actual results.
5. Capture test execution evidence.
6. Classify each test as PASS, FAIL or BLOCKED.
7. Generate defect details for failed test cases.
8. Generate a test execution report using docs/report-template.md.
9. Save the report to reports/run.md.

Do not modify database records or mark unexecuted tests as passed.
```

### Sample Report

![Test Execution Report](reports/screenshots/report_Screenshot.png)

## Alternative to Claude Desktop: Jan.ai

[Jan.ai](https://jan.ai/) can be used as an alternative MCP client.

1. Download and install Jan.ai from its official website.
2. Open Settings and configure the five MCP servers (Playwright, REST API, MySQL, Excel and Filesystem) using the project configuration as a reference.
3. Create an API key at [OpenRouter](https://openrouter.ai/) and configure OpenRouter as a model provider in Jan.ai. Keep your API key private.
4. Select an available free OpenRouter model that supports tool calling and verify that it works with the configured MCP servers.
5. Paste the entire test suite prompt above into Jan.ai and run the tests. Review the execution evidence and generated report.

Free model availability, rate limits and MCP compatibility may vary. Mark tests as BLOCKED if the selected model or MCP server cannot execute them.

---
