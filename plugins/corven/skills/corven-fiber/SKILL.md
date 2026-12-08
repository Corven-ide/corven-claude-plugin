---
name: corven-fiber
description: How to build and test apps on CKB Fiber (payment channels) in a Corven workspace through the corven MCP tools — starting Fiber nodes on the workspace devnet, choosing the FNN version (0.9.0, 0.10.1, 0.11.0-rc2), node counts and channel topologies, hosted LSP, CKB and UDT (token, e.g. cWBTC-style) invoices, payments and multi-hop routing. Use when the user mentions Fiber, FNN, payment channels, invoices, UDT/xUDT/stablecoin/cWBTC payments, channel topologies, multi-hop payments, V2 channels or a hosted LSP in Corven.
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
     chain and files stay; funds in those channels stay locked on the devnet),
     so say so and ask before using it.
3. `fiber_status` shows the setup and each node: running, version, pubkey,
   channels with balances in shannons and in CKB (`localBalanceCkb`), and
   `channelFeatures` on 0.11+ (FNN reports `0x1` for its channels; 0.9/0.10
   channels don't have the field). The LSP node's token is left out unless
   you pass `includeToken: true`.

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
- Each side keeps about 100 CKB in reserve, so fund channels with 200+ CKB. A
  500 CKB channel leaves about 400 CKB spendable for the funder (401 on 0.9.0).
- A new channel holds everything on the funder's side, so it can only send
  that way at first. A payment back needs the receiver to have been paid
  enough first: every hop must hold the amount plus fees. "no path found" or
  "insufficient balance" usually means exactly this, not a broken route.

## Invoices and payments

- `fiber_new_invoice` on the node that gets paid (amountCkb), then
  `fiber_pay` from the payer with the invoice string. `fiber_pay` waits for
  Success or Failed. Multi-hop works when a route exists; each intermediate
  node charges a small routing fee (0.1% per hop in tests: 50 CKB over
  1→2→3→4 cost 0.10005 CKB).
- To check whether an invoice was paid (e.g. in a paywall), call
  `get_invoice` on the receiving node with the payment hash and look at
  `status` (`Open` before, `Paid` after). Confirm field names with `fiber_rpc`
  before relying on them; they can change between versions.
- `fiber_rpc` calls any node method on nodes 1–6 directly (params as in the
  FNN RPC docs; amounts there are hex shannons, e.g. 100 CKB = `"0x2540be400"`).
  Tool inputs like `amountCkb` are in CKB.

## UDT (token) payments

Fiber's testnet guides pay with cWBTC from a faucet. On Corven's devnet the
same flow uses a devnet xUDT that every node already whitelists:

1. `fiber_issue_udt` (node, amount) puts tokens in a node's wallet; check
   with `fiber_udt_balances`. Fund every node that will open a channel.
2. `fiber_open_channel` or `fiber_open_channels` with `udtAmount`: Corven
   opens the channel with the token and accepts it on the other node (UDT
   channels are never auto-accepted here).
3. `fiber_new_invoice` with `udtAmount` (instead of `amountCkb`), then
   `fiber_pay` as usual. Multi-hop works; routing fees are paid in the token.

UDT amounts are raw whole units (no decimals): "10" means 10 units, not 10
tokens. In `fiber_status`, UDT channels have `asset: "udt"` and balances in
units. Channels still use some CKB for capacity and fees.

## Apps in the workspace

- Apps reach node N at the `rpcUrl` from `fiber_status`
  (`http://ckb-node:31714` for node 1, `:31715` for node 2, and so on).
- The workspace has Python 3 (standard library), Rust/cargo, curl and jq.
  It has no Node.js yet.
- Start long-running servers in the background (`setsid nohup … &`) and keep
  using the workspace: it stops after about 20 idle minutes.
- For a web UI (a payment dashboard, a shop): Bind servers to 0.0.0.0, use relative URLs, then call list_ports to get the preview link for the user.
  Fiber and CKB node ports are never given preview links.

## Hosted LSP (0.11.0-rc2)

- `start_fiber` with `version: "0.11.0-rc2"` and `lspNode: N`.
- That node's RPC needs `Authorization: Bearer <authToken>`; get the token
  with `fiber_status` and `includeToken: true` only when an app needs it.
  Corven adds it for its own tools and `fiber_rpc`.
- A call without a valid token still returns HTTP 200, with a JSON-RPC error
  `-32999 Unauthorized` in the body: check the body, not the status code.
- `lsp_get_status`, `lsp_register_tenant`, `lsp_list_tenants`,
  `lsp_get_payment_delivery` and the external funding / signing methods
  (`open_channel_with_external_funding`, `submit_signed_funding_tx`, …) are
  reachable through `fiber_rpc`. Corven does not run LSP tenants or the LSP
  SDK for you; 0.11 is a release candidate.
