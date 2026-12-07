---
name: corven-fiber
description: How to build and test apps on CKB Fiber (payment channels) in a Corven workspace through the corven MCP tools — starting Fiber nodes on the workspace devnet, choosing the FNN version (0.9.0, 0.10.1, 0.11.0-rc2), node counts and channel topologies, hosted LSP, invoices, payments and multi-hop routing. Use when the user mentions Fiber, FNN, payment channels, invoices, channel topologies, multi-hop payments, V2 channels or a hosted LSP in Corven.
---

# Fiber in Corven workspaces

Each Corven workspace can run a private Fiber network on its own CKB devnet:
2–6 funded Fiber nodes, no faucet, no public peers. It is a devnet: invoices
use the `Fibd` currency and nothing touches testnet or mainnet.

## Start

1. The workspace must be RUNNING (`start_workspace`, poll `get_workspace`).
2. `start_fiber` starts the devnet if needed, then the nodes. Options:
   - `version`: `0.9.0` (default), `0.10.1`, or `0.11.0-rc2` (V2 channels, hosted LSP).
   - `nodes`: 2–6 (default 2).
   - `lspNode`: run the hosted LSP service on that node (0.11+ only).
   - `fresh: true`: needed to change the version, node count or LSP node of an
     existing setup. It deletes the Fiber nodes and their channels (the devnet
     chain and files stay), so say so and ask before using it.
3. `fiber_status` shows the setup and each node: running, version, pubkey,
   channels with balances in shannons (1 CKB = 100,000,000 shannons).

If `start_fiber` says the devnet was created before Fiber support, the fix is
`reset_devnet`, which deletes the devnet chain and contracts deployed to it.
Ask the user first.

## Channels and topologies

- One channel: `fiber_open_channel` (fromNode, toNode, amountCkb). Waits for
  ChannelReady (about 15–40 s).
- Several: `fiber_open_channels` with `preset` (`line` 1-2-3…, `star` 1 to
  each, `ring`) or explicit `links`. It opens channels that share a node one
  after another and waits until node 1's graph knows them, so multi-hop
  payments can route.
- Each side keeps about 99 CKB in reserve, so fund channels with 200+ CKB. A
  500 CKB channel leaves about 401 CKB spendable for the funder.
- A channel only carries funds one way at first: the funder holds the balance.

## Invoices and payments

- `fiber_new_invoice` on the node that gets paid (amountCkb), then
  `fiber_pay` from the payer with the invoice string. `fiber_pay` waits for
  Success or Failed. Multi-hop works when a route exists; intermediate nodes
  charge a small routing fee (about 0.1% in tests).
- To check whether an invoice was paid (e.g. in a paywall), call
  `get_invoice` on the receiving node with the payment hash and look at
  `status` (`Open` before, `Paid` after). Confirm field names with `fiber_rpc`
  before relying on them; they can change between versions.
- `fiber_rpc` calls any node method directly (params as in the FNN RPC docs;
  amounts there are hex shannons, e.g. 100 CKB = `"0x2540be400"`).

## Apps in the workspace

- Apps reach node N at the `rpcUrl` from `fiber_status`
  (`http://ckb-node:31714` for node 1, `:31715` for node 2, and so on).
- The workspace has Python 3 (standard library), Rust/cargo, curl and jq.
  It has no Node.js yet.
- Start long-running servers in the background (`setsid nohup … &`) and keep
  using the workspace: it stops after about 20 idle minutes.

## Hosted LSP (0.11.0-rc2)

- `start_fiber` with `version: "0.11.0-rc2"` and `lspNode: N`.
- That node's RPC needs `Authorization: Bearer <authToken>` (from
  `fiber_status`); Corven adds it for its own tools and `fiber_rpc`.
- `lsp_get_status`, `lsp_register_tenant`, `lsp_list_tenants`,
  `lsp_get_payment_delivery` and the external funding / signing methods
  (`open_channel_with_external_funding`, `submit_signed_funding_tx`, …) are
  reachable through `fiber_rpc`. Corven does not run LSP tenants or the LSP
  SDK for you; 0.11 is a release candidate.
