<p align="center"><img src="assets/logo.svg" alt="Blacksmith" width="64" height="64"></p>

# Blacksmith MCP server

Connect Cursor, Claude, Codex and other AI agents to Blacksmith over MCP. Run Proof on PRs, debug CI jobs and logs, and check caches and usage.

Blacksmith's MCP server is hosted at `https://mcp.blacksmith.sh/mcp` (Streamable HTTP, OAuth). There is nothing to install or run. This repository holds only the plugin and extension manifests that marketplaces read; full docs are at [docs.blacksmith.sh/blacksmith-mcp/overview](https://docs.blacksmith.sh/blacksmith-mcp/overview).

## What your agent can do

- **Proof:** run [Proof](https://docs.blacksmith.sh/blacksmith-mcp/overview#proof) on a pull request, wait for it, and read its findings.
- **CI jobs:** find out why a job failed from its steps, logs, test results and CPU and memory use, compare it with the last passing run, and rank slow or flaky tests.
- **Caches:** list and clean up GitHub Actions cache entries and sticky disks.
- **Usage:** Actions usage and cost, spend limits, and runner right-sizing recommendations.
- **[code]smith:** hand a task to [code]smith, which works in its own sandbox and usually opens a pull request.

You need a GitHub account in an organization with the [Blacksmith GitHub App](https://github.com/apps/blacksmith-sh) installed.

## Install

The first time you connect, your client opens a Blacksmith page in the browser. Sign in with GitHub, pick the organization, and choose an access level.

| Client | How |
| --- | --- |
| Cursor | [![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/en/install-mcp?name=blacksmith&config=eyJ1cmwiOiJodHRwczovL21jcC5ibGFja3NtaXRoLnNoL21jcCJ9), or the Blacksmith plugin in the Cursor Marketplace |
| Claude Code | `claude mcp add --transport http blacksmith https://mcp.blacksmith.sh/mcp`, then `/mcp` and **Authenticate** |
| Claude.ai and Desktop | **Customize > Connectors > Add custom connector**, paste `https://mcp.blacksmith.sh/mcp` |
| Codex | `codex mcp add blacksmith --url https://mcp.blacksmith.sh/mcp`, then `codex mcp login blacksmith` |
| VS Code | [Install in VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522blacksmith%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fmcp.blacksmith.sh%252Fmcp%2522%257D) |
| Kiro | [![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=blacksmith&config=%7B%22url%22%3A%22https%3A%2F%2Fmcp.blacksmith.sh%2Fmcp%22%7D) |
| Gemini CLI | `gemini extensions install https://github.com/useblacksmith/blacksmith-mcp`, then `/mcp auth blacksmith` |
| Cline | Ask Cline to install this repository; it follows [llms-install.md](llms-install.md) |

Other clients: add `https://mcp.blacksmith.sh/mcp` as a remote MCP server. The [docs](https://docs.blacksmith.sh/blacksmith-mcp/overview#set-up-your-client) cover ChatGPT, goose, Devin and CLI tokens for clients without OAuth.

## Access

- **Read only:** jobs, logs, tests, usage, caches, Proof results and [code]smith sessions. Nothing changes.
- **Read and write:** also runs, stops and dismisses Proof, starts and messages [code]smith sessions, and deletes caches and sticky disks. Choose this to run Proof from your agent.

Each connection covers one organization and only the repositories you can access on GitHub. Revoke it any time under **Settings > API keys** in the [Blacksmith dashboard](https://app.blacksmith.sh).

## Files

| File | For |
| --- | --- |
| `.cursor-plugin/plugin.json`, `mcp.json` | Cursor Marketplace |
| `.claude-plugin/plugin.json`, `.mcp.json` | Claude plugin directory |
| `.codex-plugin/plugin.json`, `.mcp.json` | OpenAI plugin directory (ChatGPT and Codex) |
| `gemini-extension.json`, `GEMINI.md` | Gemini CLI extensions |
| `llms-install.md` | Cline |
| `server.json` | Official MCP Registry |
| `assets/` | Logos (SVG, and PNG at 48, 256, 400 and 512 px) |

## License

[MIT](LICENSE)
