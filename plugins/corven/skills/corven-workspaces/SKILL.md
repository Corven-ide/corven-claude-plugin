---
name: corven-workspaces
description: How to work in Corven IDE workspaces through the corven MCP tools — creating, starting, editing, building, testing and deploying Nervos CKB smart contracts (Rust, RISC-V). Use when the user mentions Corven, a Corven workspace, or wants to write, build, test or deploy a CKB script there.
---

# Working in Corven workspaces

Corven workspaces run in the cloud. Each has a Rust/RISC-V build container and a
private CKB devnet. Use the `corven` MCP tools; nothing runs on the user's machine.

## Flow

1. `list_workspaces`. Reuse one the user names; otherwise `list_templates` and
   `create_workspace` (templates: `hello-world`, `simple-udt`, `time-lock`).
2. `start_workspace`, then poll `get_workspace` until `workspace.status` is
   `RUNNING` (usually under a minute). Files, build, test and commands need it running.
3. Read before you write: `list_files` (paths start with `ckb-rust-script/`), then `read_file`. `write_file` replaces
   the whole file, so send the complete new content.
4. `build` (runs `make build`), then `test`. Fix errors and repeat. Read the
   compiler output carefully; long output is trimmed to its start and end.
5. To try it on chain: `start_devnet`, `list_contracts`, `deploy_devnet`, then
   `list_deployments` / `devnet_rpc`.

## Notes

- File paths start with the project folder, `ckb-rust-script/`, e.g.
  `ckb-rust-script/contracts/<name>/src/main.rs`. Call `list_files` once before
  reading or writing so you use real paths.
- `run_command` runs `bash -lc` in the container for anything else
  (`cargo check`, `cargo test -p <crate>`, `ckb-debugger --help`). Prefer the
  dedicated tools when one fits.
- `delete_path` and `run_command` can't be undone; say what they'll do first.
- Web apps (dashboards, dev servers): Bind servers to 0.0.0.0, use relative URLs, then call list_ports to get the preview link for the user.
  Start them in the background (`setsid nohup … > app.log 2>&1 &`). The link
  (`previewUrl`) can be opened by anyone who has it, signed in or not, and
  works while the workspace runs; `get_workspace` also returns `previewUrls`.
- Workspaces stop after a period without use. If a tool says the runtime is not
  running, start it again.
- A tool error starting with "Invalid, expired or revoked access token" means
  the user needs a new token at https://corvanide.space/settings#mcp, then
  `/plugin` > corven > configure.
