# Corven for Claude

A Claude Code plugin that connects Claude to [Corven IDE](https://corvanide.space):
cloud workspaces for Nervos CKB smart contracts (Rust, RISC-V), each with a
private CKB devnet and an optional private Fiber network. Claude can create and
start your workspaces, read and edit files, build and test contracts, run
commands in the workspace container, deploy to the devnet, and build Fiber
payment-channel apps. Everything runs in Corven's cloud, not on your machine.

## Install

1. Create an access token at **https://corvanide.space/settings#mcp**
   (Settings > MCP & Access Tokens). Copy it; it is shown once.
2. In Claude Code, add this marketplace and install the plugin:

   ```text
   /plugin marketplace add Corven-ide/corven-claude-plugin
   /plugin install corven@corven
   ```

   Or from a terminal:

   ```bash
   claude plugin marketplace add Corven-ide/corven-claude-plugin
   claude plugin install corven@corven
   ```

3. When asked, paste your access token. It is stored in your system keychain,
   not in a settings file. Then run `/reload-plugins` (or restart Claude Code).
4. Check it: run `/corven:status`, or ask "list my Corven workspaces".

To change or replace your token later: `/plugin`, pick **corven**, then
**Configure**.

## What you can ask

- "Create a Corven workspace from the simple-udt template, start it and build it"
- "In my time-lock workspace, make the lock also accept a second owner, then run the tests"
- "Deploy hello-world to my devnet and show the deployment"
- "Start Fiber 0.11.0-rc2 with 3 nodes in a line and send a multi-hop payment from node 1 to node 3"
- "Issue devnet UDT to my Fiber nodes and pay a token invoice over a UDT channel"
- "Build a pay-per-request API on Fiber in a new workspace and prove it works"
- "Start the dashboard in my agent-market workspace and give me the preview link"

Claude asks before anything that can't be undone (deleting files, running
shell commands).

## What's included

| Part | |
|---|---|
| MCP server `corven` | 36 tools: workspaces, files, build, test, run, debug, devnet, deploy, Fiber (CKB and UDT), web app previews (`list_ports`) |
| Skill `corven-workspaces` | The Corven workflow, so Claude starts workspaces before building, reads before writing, and so on |
| Skill `corven-fiber` | Fiber on the devnet: versions (0.9.0, 0.10.1, 0.11.0-rc2), 2–6 nodes, topologies, CKB and UDT invoices, multi-hop payments, hosted LSP |
| Command `/corven:status` | Checks the connection and lists your workspaces |

## Settings

| Option | |
|---|---|
| `access_token` | Your Corven access token (`cvn_pat_...`). Required, kept in the keychain. |
| `server_url` | MCP endpoint. Default `https://staging-api.corvanide.space/api/mcp`; change it only for a self-hosted Corven backend. |

## For a team or project

Commit this to a project's `.claude/settings.json` so everyone who opens it in
Claude Code is offered the plugin (each person still uses their own token):

```json
{
  "extraKnownMarketplaces": {
    "corven": { "source": { "source": "github", "repo": "Corven-ide/corven-claude-plugin" } }
  },
  "enabledPlugins": { "corven@corven": true }
}
```

## Privacy and access

The plugin sends your requests and token only to the Corven API. A token can
use your workspaces and nothing else in your account (no wallet actions, no
creating more tokens). Revoke it any time at https://corvanide.space/settings#mcp.

Claude.ai in the browser and the Claude Desktop chat tab need OAuth sign-in,
which Corven doesn't support yet; this plugin is for Claude Code.
