# QuantChat Messaging Server

QuantChat Messaging Server is the instant-messaging backend for QuantChat, served at
`https://chat.quantrinity.in`. It is a Quantrinity fork of
[OpenIMSDK/Open-IM-Server](https://github.com/openimsdk/open-im-server), licensed under
Apache-2.0.

The server handles users, friends, groups, conversations, message storage, push, and the
real-time WebSocket gateway. QuantChat clients talk to it over the HTTP API and the
WebSocket gateway. Identity comes from QuantID, and voice/video calls use LiveKit.

## License and the AGPL ban (ADR-023)

- This repository is Apache-2.0. The upstream `LICENSE` file is kept unchanged.
- Upstream attribution is recorded in [`NOTICES.txt`](NOTICES.txt).
- ADR-023 bans the AGPL-3.0 `openimsdk/openim-sdk-core` client SDK. It must not be added
  to `go.mod`, imported from Go code, vendored, or checked out in CI.
  [`.github/workflows/quant-ci.yml`](.github/workflows/quant-ci.yml) fails the build if it
  appears. The upstream SDK benchmark job that checked it out was removed from
  `go-build-test.yml`.
- QuantChat clients must use their own Apache-2.0/MIT-compatible client code against the
  server's documented HTTP and WebSocket protocols.

## Ports

| Service | Port | Config |
| --- | --- | --- |
| HTTP API (`openim-api`) | `10002` | `config/openim-api.yml` (`api.ports`) |
| WebSocket gateway (`openim-msggateway`) | `10001` | `config/openim-msggateway.yml` (`longConnSvr.ports`) |

In production, a reverse proxy terminates TLS for `chat.quantrinity.in` and forwards the
API and WebSocket paths to these ports.

## Configuration

Copy [`.env.quantrinity.example`](.env.quantrinity.example) to a local, untracked env file
and fill in the values. Secrets belong in the deployment secret store, never in git.

| Variable | Purpose |
| --- | --- |
| `QUANTCHAT_PUBLIC_URL` | Public origin, `https://chat.quantrinity.in` |
| `QUANTID_ISSUER` | QuantID OIDC issuer, `https://id.quantmail.in/oidc` |
| `QUANTID_CLIENT_ID` / `QUANTID_CLIENT_SECRET` | OIDC client credentials for QuantChat |
| `LIVEKIT_URL` | LiveKit server URL for calls |
| `LIVEKIT_API_KEY` / `LIVEKIT_API_SECRET` | LiveKit credentials |

The QuantID and LiveKit variables document the integration contract. The upstream server
code does not read them yet; wiring them in is follow-up work.

The upstream service configuration (MongoDB, Redis, Kafka, MinIO, etcd, ports) still
lives in `config/*.yml` and `.env`, unchanged from upstream.

## Build and run

The build tooling is unchanged from upstream. It uses Go and
[mage](https://magefile.org/):

```bash
docker compose up -d   # MongoDB, Redis, Kafka, MinIO, etcd
mage build
mage start
mage check
```

See the upstream documentation in `docs/` for deployment details.

## Repository metadata

- [`REPO_MANIFEST.json`](REPO_MANIFEST.json): product, domain, ports, and upstream license.
- The Go module path is still `github.com/openimsdk/open-im-server/v3`. Renaming it would
  touch every import and is out of scope for this rebrand.

## Upstream

- Upstream project: https://github.com/openimsdk/open-im-server
- Upstream license: Apache-2.0
- Translated upstream READMEs (`README_zh_CN.md`, `docs/readme/`) are kept for reference.
  Their links to the upstream SDK are historical and do not make it a dependency.
