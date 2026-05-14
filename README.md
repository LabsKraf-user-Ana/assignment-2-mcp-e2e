# Assignment 2 - Claude Desktop MCP E2E Test

## Objective

Use Claude Desktop with four MCP servers to execute an end-to-end test scenario against https://www.codeslaps.com.

## MCP Servers Configured

- Playwright MCP
- Excel MCP
- REST API / Swagger MCP
- File Server MCP

## Test Scenario

Claude Desktop was prompted to use all available MCP tools to run an end-to-end test.

The scenario included:

1. Using Playwright MCP to navigate to https://www.codeslaps.com.
2. Taking a screenshot of the homepage.
3. Listing all navigation links on the homepage.
4. Using the REST API / Swagger MCP to make a GET request to https://www.codeslaps.com.
5. Verifying that the HTTP response status is 200.
6. Using the File Server MCP to save a `test-report.txt` file.
7. Using the Excel MCP to create a `test-results.xlsx` file with the columns:
   - Test Name
   - Status
   - Timestamp
   - Notes

## Folder Structure

```txt
assignment-02/
├── README.md
├── evidence/
│   ├── 01-claude-mcp-servers.png
│   ├── 02-claude-prompt.png
│   ├── 03-playwright-screenshot.png
│   ├── 04-rest-api-200.png
│   ├── 05-filesystem-report-created.png
│   └── 06-excel-file-created.png
└── mcp-tests/
    ├── swagger.json
    ├── test-report.txt
    ├── test-results.xlsx
    └── prompt-used.txt