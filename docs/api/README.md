# IXO Protocol node APIs

An `ixod` node exposes three API surfaces. All three are open: queries need no credential, and
transactions are authorised by the Cosmos signatures inside the signed transaction, not by the
connection.

| Surface | What it is for | Reference |
| --- | --- | --- |
| CometBFT RPC | Broadcast signed transactions, read blocks, transaction results, validators, node status; websocket event subscriptions | [CometBFT v0.38 RPC](https://docs.cometbft.com/v0.38/rpc/) |
| REST (gRPC-gateway) | HTTP/JSON GET routes for module state (Cosmos SDK, IBC, CosmWasm and the IXO modules), plus `POST /cosmos/tx/v1beta1/txs` to broadcast | [`lib/docs/swagger-ui/swagger.yaml`](../../lib/docs/swagger-ui/swagger.yaml) (Swagger 2.0, generated from `proto/` by `make proto-swagger-gen`); also served by each node at `/swagger/` |
| gRPC | The same `Query` and `Msg` services as protobuf, over HTTP/2 with TLS on port 443; server reflection is enabled | [`proto/`](../../proto) in this repo; [Cosmos SDK v0.50 gRPC, REST and CometBFT endpoints](https://docs.cosmos.network/sdk/v0.50/learn/advanced/grpc_rest) |

IXO module routes live under `/ixo/<module>/v1beta1/...` (bonds, claims, entity, epochs, iid,
liquidstake, mint, names, smartaccount, token). Upstream module routes are documented by
[Cosmos SDK v0.50](https://docs.cosmos.network/sdk/v0.50/user/run-node/interact-node),
[ibc-go v8](https://ibc.cosmos.network/v8/) and [wasmd](https://github.com/CosmWasm/wasmd).

## Public hosts

| Network (chain id) | CometBFT RPC | REST | gRPC |
| --- | --- | --- | --- |
| Mainnet (`ixo-5`) | `https://impacthub.ixo.world/rpc/`, `https://rpc.impacthub.ixo.earth` | `https://impacthub.ixo.world/rest/` | `impacthub-grpc.ixo.world:443` |
| Mainnet archive (full history) | `https://archive.impacthub.ixo.earth/rpc/`, `https://rpc.archive.impacthub.ixo.earth` | `https://archive.impacthub.ixo.earth/rest/` | `grpc.archive.impacthub.ixo.earth:443` |
| Testnet (`pandora-8`) | `https://testnet.ixo.earth/rpc/`, `https://rpc.testnet.ixo.earth` | `https://testnet.ixo.earth/rest/` | `testnet-grpc.ixo.earth:443` |
| Testnet archive | `https://archive.testnet.ixo.earth/rpc/`, `https://rpc.archive.testnet.ixo.earth` | `https://archive.testnet.ixo.earth/rest/` | `archive.testnet-grpc.ixo.earth:443` |
| Devnet (`devnet-1`) | `https://devnet.ixo.earth/rpc/` | `https://devnet.ixo.earth/rest/` | `devnet-grpc.ixo.earth:443` |
| Devnet archive | `https://archive.devnet.ixo.earth/rpc/` | `https://archive.devnet.ixo.earth/rest/` | `archive.devnet-grpc.ixo.earth:443` |

Swagger UI for the REST routes: `https://impacthub.ixo.world/swagger/`, `https://testnet.ixo.earth/swagger/`,
`https://devnet.ixo.earth/swagger/`. A node serves the swagger file built into its binary, so a change to
`swagger.yaml` appears there only after the network upgrades to a release that contains it.

## Limits on the public mainnet hosts

- Rate limit per client IP (nginx), excess requests get `429`: 90 requests per second (burst 90) on
  `impacthub.ixo.world`, `rpc.impacthub.ixo.earth` and `impacthub-grpc.ixo.world`; 2 requests per
  second (burst 10) on `rpc.archive.impacthub.ixo.earth` and `grpc.archive.impacthub.ixo.earth`.
- Transaction and block searches must include an exact match. `GET /cosmos/tx/v1beta1/txs` (REST) and
  `tx_search` / `block_search` (RPC, URL form) are refused with `400` and
  `{"error":"search must include an equality filter", ...}` when no `query`/`events` value contains an
  `=` condition (for example `message.sender='ixo1...'` or `tx.hash='...'`). A height range alone is
  not accepted. This applies to all mainnet REST and RPC hosts, archive included. JSON-RPC POST
  bodies, websocket and gRPC are not filtered.

For heavy reads (history, lists across many entities), use the IXO Blocksync GraphQL API instead of
the node. Client libraries: [`@ixo/impactxclient-sdk`](https://github.com/ixofoundation/ixo-multiclient-sdk)
(generated RPC/REST query and transaction clients).
