# roint-network-core

The contract and core services of the **ROInt Open API**: free, open access to the ROInt
network's data, proofs, rewards, and AI modules.

## OpenAPI spec

[`openapi/roint-v1.yaml`](openapi/roint-v1.yaml) (OpenAPI 3.1) is the single source of truth for
`/v1`. The network server (`roint-user-dashboard`) serves it at `/v1/openapi.json` and is checked
against it on every change.

| Group | Endpoints |
|---|---|
| Network | `GET /v1`, `/v1/network`, `/v1/contracts` |
| Nodes | `GET /v1/nodes`, `/v1/nodes/{id}`, `/v1/nodes/{id}/readings`, `/v1/nodes/{id}/uptime` |
| Uploads & proofs | `GET /v1/uploads`, `/v1/uploads/{hash}` (Merkle proof), `/v1/commitments`, `/v1/commitments/{id}` (live chain check) |
| Datasets | `GET /v1/datasets`, `/v1/datasets/{day}` (CSV, hash on-chain, CC BY 4.0) |
| Samples & events | `GET /v1/sessions`, `/v1/sessions/{id}`, `/v1/events` |
| Rewards | `GET /v1/rewards/{address}`, `/v1/rewards/epochs`, `/v1/rewards/epochs/{number}` |
| AI | `GET /v1/models`, `/v1/models/{id}` (model card), `POST /v1/models/{id}/predict` |

Conventions: `{ "data": … }` for one object, `{ "data": [ … ], "page": { number, size, total, pages } }`
for lists, `{ "error": { code, message } }` for errors; ISO-8601 UTC times; token amounts as
`{ wei, tROINT }` strings; open CORS. Nodes run by the open simulator are marked
`simulated: true` (filter with `origin=real`).

```bash
curl https://roint.network/v1/nodes?origin=real
curl https://roint.network/v1/nodes/302babc01a8f7d64/readings?sensor=MQ-3
curl -X POST https://roint.network/v1/models/smell-events/predict -H 'Content-Type: application/json' -d '{"features":[0.6,0.4,2.8,0.1]}'
```

## Changing the API

1. Edit `openapi/roint-v1.yaml`. Additive changes only within v1 (new fields, endpoints, enum
   values documented as open); anything breaking waits for v2.
2. In `roint-user-dashboard`: `npm run spec:sync`, implement the handler under `app/v1/…`,
   then `npm test` (every path has a handler) and `npm run test:api` (every response validates
   against the spec on a running server).

Human-readable reference with live requests: **https://roint.network/developers/reference**.

## Keys and limits (v1.1)

No key needed. A free key from the app (`/app/api`, sign in with your wallet) raises the limits;
send it as `X-API-Key`. Per minute / per day: anonymous 30 / 1 000, free 300 / 50 000, research
1 200 / 500 000 (on request). Every response has `X-RateLimit-*` headers; `429` comes with
`Retry-After`.

## Next (see the handbook's roadmap)

SDKs: Python [`roint-sdk-python`](https://github.com/roint-network/roint-sdk-python)
([`pip install roint`](https://pypi.org/project/roint/)) and TypeScript [`roint-sdk`](https://github.com/roint-network/roint-sdk)
([`npm install @roint/sdk`](https://www.npmjs.com/package/@roint/sdk)).
Next here: the standalone gateway service and AI training workers.

Licence: Apache-2.0. Data served by the API: CC BY 4.0.

## Contributing

Issues and pull requests are welcome. Read the [contributing guide](https://github.com/roint-network/.github/blob/main/CONTRIBUTING.md)
(branches, versions, CI) and the [code of conduct](https://github.com/roint-network/.github/blob/main/CODE_OF_CONDUCT.md). Report
vulnerabilities privately as described in [SECURITY.md](https://github.com/roint-network/.github/blob/main/SECURITY.md), never in a public issue.
Changes are listed in [CHANGELOG.md](CHANGELOG.md).

## Licence

Apache-2.0 (see [LICENSE](LICENSE)).
