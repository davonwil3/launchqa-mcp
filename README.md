# LaunchQA MCP Server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-davonwil3-launchqa-mcp-6b40cb00/badge.svg)](https://www.tensorblock.co/mcp/servers/github-davonwil3-launchqa-mcp-6b40cb00)

This repository contains the connection docs and plugin configuration for the LaunchQA MCP server. LaunchQA is an AI QA engineer that tests websites and web apps before launch. The server lets your AI coding tool read confirmed findings, pick up fixes you've approved, and record what it changed.

LaunchQA hosts the server over Streamable HTTP. It's available in LaunchQA early-access beta workspaces. This repository doesn't contain the server's source code.

Full setup guide: [LaunchQA MCP Server docs](https://launchqa.io/docs/mcp?utm_source=mcp-directory&utm_medium=referral&utm_campaign=mcp-listings)

## Create a token

A workspace owner or admin opens **Settings**, goes to **Integrations**, and clicks **Create token** on **Coding assistants**. If this client should also record fixes, save test and retest requests, or cancel queued requests, check **Allow this token to queue tests and retests**. Leave it unchecked to create a token that can only read findings and pick up approved fix tasks.

The token is shown once, starts with `lqmcp_`, and expires after 30 days. Never commit it. If you lose a token or think someone else has seen it, a workspace owner or admin can revoke it in **Settings > Coding agents**. A revoked token gets a 401 response right away.

## Connect

Endpoint: `POST https://launchqa.io/api/v1/mcp`

Send `Authorization: Bearer lqmcp_YOUR_TOKEN` with every request. These are standard MCP configurations for clients that support Streamable HTTP and custom headers. We tested the Cursor CLI end to end with `list_findings`, `request_retest` and `get_run_status`. An MCP protocol check from Claude Code also passed. We haven't recorded a successful connection from VS Code.

### Cursor

Add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "launchqa": {
      "url": "https://launchqa.io/api/v1/mcp",
      "headers": {
        "Authorization": "Bearer lqmcp_YOUR_TOKEN"
      }
    }
  }
}
```

If you install this repository as a Cursor plugin, a Cursor team admin can set LAUNCHQA_MCP_TOKEN under Plugins. Individual users should add LaunchQA through ~/.cursor/mcp.json or the Add LaunchQA to Cursor panel in LaunchQA.

### Claude Code

```bash
claude mcp add --transport http launchqa https://launchqa.io/api/v1/mcp --header "Authorization: Bearer lqmcp_YOUR_TOKEN"
claude mcp list
```

### VS Code

Set `LAUNCHQA_MCP_TOKEN` in the environment that VS Code runs in, then add this to `~/.copilot/mcp-config.json`:

```json
{
  "mcpServers": {
    "launchqa": {
      "type": "http",
      "url": "https://launchqa.io/api/v1/mcp",
      "headers": {
        "Authorization": "Bearer ${LAUNCHQA_MCP_TOKEN}"
      },
      "tools": ["*"]
    }
  }
}
```

### Kilo and other clients

Other clients that support Streamable HTTP and custom headers can try the same endpoint and Authorization header.

Kilo Code supports remote MCP servers over Streamable HTTP with custom headers. The configuration below follows Kilo's documentation. We have not tested Kilo with LaunchQA. Add it to `kilo.json` or `kilo.jsonc`. The Kilo marketplace configuration is in [`kilo/mcps/launchqa/MCP.yaml`](kilo/mcps/launchqa/MCP.yaml).

```json
{
  "mcp": {
    "launchqa": {
      "type": "remote",
      "url": "https://launchqa.io/api/v1/mcp",
      "headers": {
        "Authorization": "Bearer lqmcp_YOUR_TOKEN"
      }
    }
  }
}
```

## Tools

| Tool | What it does |
| --- | --- |
| `list_applications` | Lists the applications recorded in your workspace. |
| `get_application_status` | Returns the status of one application based on its recorded findings and policy. |
| `list_findings` | Lists confirmed findings, with optional filters. By default it returns open findings. Use status all to include resolved ones. |
| `get_finding` | Returns one confirmed finding by its ID. |
| `get_fix_package` | Returns the fix task for a finding and records pickup after approval. |
| `get_run_status` | Returns the status of a queued job. |
| `request_test` | Saves a test request for an application. LaunchQA doesn't run the test from this request. Start the test in LaunchQA. |
| `request_retest` | Re-runs the check for a confirmed finding. Use `get_run_status` to check the status of the run. |
| `report_fix` | Records a note about a fix without marking the finding as fixed. |
| `cancel_run` | Cancels an unfinished job. A finished verification can't be cancelled. |

`request_test`, `request_retest`, `report_fix`, and `cancel_run` need a token with the extra permission and `confirmation: true`. request_test, request_retest and cancel_run also require an idempotencyKey of 8 to 200 characters.

Tell your agent not to edit source for a finding until you've approved it. A finding stays open until LaunchQA verifies the fix. The MCP server itself doesn't write source code, merge, deploy, run shell commands, or query SQL.

## License

MIT. See [LICENSE](LICENSE).

## Support

Email hello@launchqa.io. See the [privacy policy](https://launchqa.io/privacy) for how LaunchQA handles data.
