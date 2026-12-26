# Hindsight Compose App

The Hindsight memory service: an agent memory API plus a Control Plane web UI in one rootless container via plain Compose. Every bank, memory, page and operation persists across restarts in the data directory (`DATA_ROOT`, default `./data`), the embedded PostgreSQL database. Unofficial, no wrappers, no lock-in.

## Try it

1. Copy `.env.example` to `.env`, set an LLM API key, and generate one key for the API and UI:
   ```sh
   cp .env.example .env
   openssl rand -hex 32
   ```
   Paste the generated value into `HINDSIGHT_API_TENANT_API_KEY`, `HINDSIGHT_CP_ACCESS_KEY` and `HINDSIGHT_CP_DATAPLANE_API_KEY`, and set `HINDSIGHT_API_LLM_API_KEY` to your provider key.
2. Start it with `podman compose up -d` (or `compose up -d`) and open http://localhost:9999 (or your `PORT_UI`). Sign in with `HINDSIGHT_CP_ACCESS_KEY`. The API listens on http://localhost:8888 (or your `PORT_API`).
3. In the Control Plane, create a bank and test a query. You can also check the API directly:
   ```sh
   curl -fsS -H "Authorization: Bearer your-api-key" \
     http://localhost:8888/v1/default/banks
   ```
4. Restart the app (`podman compose restart`) and confirm the bank survived. It lives in `DATA_ROOT`.

## Configuration

`.env.example` is a working OpenAI setup: `gpt-4o-mini` for extraction, consolidation and reflect, `text-embedding-3-small` for embeddings, and `rrf` for reranking. Change `HINDSIGHT_API_LLM_PROVIDER`, `_MODEL` and `_API_KEY` (and optionally `_BASE_URL`) to use another provider.

Set `DATA_ROOT` in `.env` to the host directory for the embedded PostgreSQL database; it defaults to `./data` inside this folder and accepts an absolute path.

The full image bundles the local embedding and reranker models, so embeddings run in-process by default and reranking can use a local model. Set `HINDSIGHT_API_EMBEDDINGS_PROVIDER` to a remote provider (e.g. `openai`) to offload embeddings, and `HINDSIGHT_API_RERANKER_PROVIDER` to `rrf` to fuse the search arms without a model. See the [Hindsight configuration reference](https://hindsight.ai/oss/developer/configuration) for the full list.

## Troubleshooting

`Permission denied` while the embedded database starts means the `DATA_ROOT` directory is not writable by the container user. The image runs as UID 1000; rootless Podman's `userns_mode: keep-id` maps your host user into the container, so run Compose as the user that owns it and do not run the container with `--user`.

`401 Unauthorized` from the API means the request is missing `Authorization: Bearer <HINDSIGHT_API_TENANT_API_KEY>`, or the key does not match. The UI signs in with `HINDSIGHT_CP_ACCESS_KEY` and sends `HINDSIGHT_CP_DATAPLANE_API_KEY` to the API, which must match the tenant API key. The example uses one value for all three.

If the UI loads but every API call fails, `HINDSIGHT_CP_DATAPLANE_API_KEY` does not match `HINDSIGHT_API_TENANT_API_KEY`. If API calls succeed without a token, `HINDSIGHT_API_TENANT_EXTENSION` is missing and the API is running unauthenticated.

Errors about local embedding or reranker models while running the slim image mean it has no local models. Set `HINDSIGHT_API_EMBEDDINGS_PROVIDER` to a remote provider and `HINDSIGHT_API_RERANKER_PROVIDER` to `rrf` or another remote provider, or use the full image.

`Address already in use` means `PORT_API` or `PORT_UI` collides with another app. Change it in `.env` and recreate the container.

## Data

`DATA_ROOT` (default `./data`) → `/home/hindsight/.pg0` — the embedded PostgreSQL database holding every bank, memory, page and operation. It is the only state; back it up while the container is stopped. Deleting it resets the instance.

## Security

The API requires a bearer token and the UI requires the access key when the example auth settings are kept. Anyone with the API key can read and write every bank.

Both ports are published on all host interfaces. Bind them to `127.0.0.1` in `compose.yaml`, or firewall them, before exposing the app beyond a trusted network.

The app runs rootless under Podman's `keep-id` mapping, with `security_opt: label=disable` so the `DATA_ROOT` bind mount is used without an SELinux relabel. The API, UI and database share the container; use separate instances if you need stronger isolation.

## Image

Pinned to `ghcr.io/vectorize-io/hindsight:1.3.1`. The full image bundles the local ML models, so embeddings and reranking can run in-process; the example `.env` points embeddings at OpenAI and reranking at `rrf`. The `-slim` tag omits the local models and needs remote providers for both.

To update, change the tag in `compose.yaml`, then:
```sh
podman compose pull
podman compose up -d --force-recreate
```
Back up `DATA_ROOT` first; schema migrations run on startup.

## Credits

Hindsight belongs to the [Hindsight AI project](https://github.com/hindsightai/hindsight) and is released under the [MIT License](https://github.com/hindsightai/hindsight/blob/main/LICENSE). This compose app is unofficial and not affiliated with Hindsight AI.
