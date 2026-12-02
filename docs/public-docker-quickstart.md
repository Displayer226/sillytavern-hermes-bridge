# Public Docker Quick Start — local text setup

This guide configures one local SillyTavern-to-Hermes text path. It uses the pinned Hermes source commit recorded in this repository, a local session proxy build, and the Hermes Bridge extension. The extension runs in SillyTavern; the session proxy is the local service that forwards requests to Hermes. The stack binds its only host port to loopback. The session proxy allows only Hermes's `default` profile in this path: it rejects explicit non-default selections sent through its HTTP or WebSocket APIs, and discards a saved non-default selection before restoring a session so the session uses `default`. It does not configure tools, a host workspace, voice, remote access, or multi-user use.

**Validation status:** on 2026-12-02, the public text-only path passed in an isolated VM using an anonymous GitHub clone at published bridge commit `ad89b2db59482b4d9c5f41faaf35c1387266f8b0` and Hermes submodule `e8114f7b73be5b0e43ae6edd39055653ad74b09a`. The test used Docker Engine 29.10.1, Compose 5.8.1, SillyTavern 1.19.1, and a local synthetic OpenAI-compatible provider. Two streamed turns completed, and the second provider request contained the first exchange and the new message once each. After a proxy-only restart, the same-page browser harness reload timed out. A new Chromium window reopened the same chat and sent the second turn without resending the first. The synthetic provider rejected auxiliary non-streaming requests and other endpoint probes, so those paths remain unvalidated. Real-model behavior was evaluated in the separate check below.

An earlier test on 2026-09-25 passed the text-only conversation and session-proxy-only restart flow in a disposable VM using Docker Engine 29.8.1 and Compose 5.5.1. That run used a fresh local Git clone created from a local Git bundle, at bridge commit `97c73bd9639a42b1f0d80b82c9b77bdbfe9b67e3` with Hermes submodule `5661709c997cb5557cc337fd428b44c598ab43ca`.

**Limited real-model check.** On 2026-12-02, an isolated VM ran published
bridge commit `d032a37de63dea0bed158b2843431fb737fa10aa` with Hermes
`e8114f7b73be5b0e43ae6edd39055653ad74b09a`, SillyTavern 1.19.1, and
`qwen3.6-27b` through a local OpenAI-compatible provider. One run verified
same-page WebSocket reconnection after a proxy-only restart and recall in
the same chat. Its third send timed out. A separate two-turn check in a
fresh chat verified French-to-English switching, one generation request
per message, and normal stream termination. The browser harness observed
chat persistence and the release of SillyTavern's send lock after each
turn before treating send as available.

The real-model checks cover this model and setup. They recorded counts
and HTTP status for auxiliary calls. The purpose and output of those
calls, longer conversations, and cross-chat memory remain untested.

## Requirements

- Linux with Docker Engine and Docker Compose v2.33.1 or newer.
- Git with submodule support; Node.js and npm for building the extension.
- SillyTavern available to the browser on the same host.
- A model-provider account and API key accepted by Hermes, or a reachable OpenAI-compatible endpoint.

Clone the public repository and its pinned Hermes submodule:

```sh
git clone --recurse-submodules https://github.com/Displayer226/sillytavern-hermes-bridge.git sillytavern-hermes-bridge
cd sillytavern-hermes-bridge
git -C hermes-agent rev-parse HEAD
# Expected: e8114f7b73be5b0e43ae6edd39055653ad74b09a
python3 scripts/check-public-hermes-pin.py
```

The check compares the recorded gitlink, checked-out commit, tracked and untracked changes, image tag, this guide, and the current provenance revision and fork URL. It does not inspect ignored files. Compose builds from the local checkout; the image tag is a label, not a source pin. Use a clean clone without extra build-context files for a reproducible build. The Hermes Dockerfile does not consume a `HERMES_GIT_SHA` build argument.

The ingress runs as UID/GID `101:101` and must be able to read the bind-mounted `images/public-proxy-ingress/nginx.conf` on the host. A restrictive clone umask can make the file unreadable and prevent ingress startup. If needed, make only this public configuration file readable:

```sh
chmod a+r images/public-proxy-ingress/nginx.conf
```

## Configure credentials and provider

Create a private Compose environment file. The tracked example contains placeholders and local defaults; it is suitable for configuration validation, not startup.

```sh
cp .env.public.example .env.public
chmod 600 .env.public
openssl rand -hex 32  # generate WS_TOKEN
openssl rand -hex 32  # generate HERMES_DASHBOARD_BASIC_AUTH_SECRET
openssl rand -base64 24  # generate HERMES_DASHBOARD_BASIC_AUTH_PASSWORD
```

Set a private username and the three independently generated values in `.env.public`. Set `CORS_ORIGINS` to the exact browser origin used by SillyTavern, including scheme and port. Do not reuse the model-provider key for the session proxy token or Dashboard credentials. Keep `.env.public` outside version control.

This stack fixes Hermes Dashboard and proxy authentication to password/basic. Browser OIDC is a separate advanced deployment described in [Hermes authentication](hermes-authentication.md); setting OIDC variables in `.env.public` does not enable it here.

Run the preflight before any Compose command that starts a container. It reports missing, duplicate, or placeholder settings without printing their values.

```sh
python3 scripts/preflight-public-quickstart.py .env.public
```

Configure Hermes with an interactive terminal before starting the long-running services. For an account provider, open the setup wizard:

```sh
docker compose --env-file .env.public -f compose.public.yaml run --rm hermes setup
```

Select the provider and model, enter its key only when required, and follow the wizard's tool-selection prompts. Then persist the no-tools policy for the default profile:

```sh
docker compose --env-file .env.public -f compose.public.yaml run --rm hermes config set context.engine compressor
docker compose --env-file .env.public -f compose.public.yaml run --rm hermes config set agent.disabled_toolsets '[all]'
```

For a keyless OpenAI-compatible endpoint, configure its model id and URL separately. The URL must be reachable from the Hermes container; `localhost` inside that container refers to Hermes itself. Do not put credentials in the URL.

```sh
MODEL_ID=your-model-name
MODEL_BASE_URL=http://model-hostname:8080/v1
docker compose --env-file .env.public -f compose.public.yaml run --rm hermes config set model.provider custom
docker compose --env-file .env.public -f compose.public.yaml run --rm hermes config set model.default "$MODEL_ID"
docker compose --env-file .env.public -f compose.public.yaml run --rm hermes config set model.base_url "$MODEL_BASE_URL"
docker compose --env-file .env.public -f compose.public.yaml run --rm hermes config set model.api_mode chat_completions
```

Run each noninteractive `config set` command separately. If scripting them, redirect stdin from `/dev/null`. Apply the no-tools settings above after either provider setup path. Hermes stores provider configuration in the named `hermes-state` volume, not in this repository.

Validate the Compose file, then build and start the local stack:

```sh
docker compose --env-file .env.public -f compose.public.yaml config --quiet
docker compose --env-file .env.public -f compose.public.yaml build
docker compose --env-file .env.public -f compose.public.yaml pull proxy-ingress
docker compose --env-file .env.public -f compose.public.yaml up -d --wait hermes proxy proxy-ingress
```

The Compose configuration sets `HERMES_PROFILE_ALLOWLIST=default`, pins the default TUI to the `context_engine` toolset, and disables registered toolsets. The session proxy enforces the profile restriction server-side, including API requests and restored session state. The authenticated schema probe creates a disposable default-profile session, waits for the completed agent build, requires `tools.show` to return zero schemas, and closes that session without submitting a prompt.

Compose health checks for the proxy and ingress use `/health/live`, so the ingress can start while Hermes is unavailable. A healthy ingress only indicates that the proxy is responding; `/health/ready` still returns 503 until the Hermes WebSocket is ready. Check readiness separately before sending a conversation.

```sh
docker compose --env-file .env.public -f compose.public.yaml run --rm --no-deps -T \
  -v "$PWD/scripts:/checks:ro" proxy python /checks/check-public-tool-schema.py \
  </dev/null
curl -fsS http://127.0.0.1:8010/health/ready
```

## Install the extension

Build the Hermes Bridge extension and copy its manifest and generated bundle into SillyTavern's third-party extension directory. Its source directory and npm package name remain `responses-proxy`:

```sh
ST_DIR=/path/to/SillyTavern
npm --prefix responses-proxy ci
npm --prefix responses-proxy run build
mkdir -p "$ST_DIR/public/scripts/extensions/third-party/responses-proxy"
cp responses-proxy/manifest.json "$ST_DIR/public/scripts/extensions/third-party/responses-proxy/"
cp -a responses-proxy/dist "$ST_DIR/public/scripts/extensions/third-party/responses-proxy/"
```

Reload SillyTavern and enable **Hermes Bridge**. In API Connections, select **Custom OpenAI** and set the base URL to `http://127.0.0.1:8010/v1`, the API key to the `WS_TOKEN` from `.env.public`, and the model to `hermes`. Set the same session proxy token in the Hermes Bridge extension panel. If needed, set the WebSocket override to `ws://127.0.0.1:8010/ws` for the session proxy. Leave profile, model, and workspace overrides empty.

After entering or changing the session proxy token in the Hermes Bridge extension panel or the session proxy WebSocket URL override, reload SillyTavern again. The extension does not reconnect live when these settings change. After the reload, reconnect **Custom OpenAI** in API Connections if SillyTavern no longer shows it as connected.

## Smoke check and limits

1. Confirm that only the ingress is published and bound to loopback with `docker compose ... ps` and `docker compose ... port proxy-ingress 8080`.
2. Confirm `/health/ready` reports the Hermes WebSocket connected and ready, and the schema probe reports zero tools.
3. In a new SillyTavern chat, send a plain text message and confirm a streamed answer.
4. Restart only the session proxy, reopen the same chat, and send another text turn.

The stack does not mount `/var/run/docker.sock`, a host workspace, or host networking. Hermes has a separate model-egress network; the session proxy has no external route. Keep the published endpoint loopback-only. The session proxy container currently runs as root; review that boundary before treating the stack as a beta.
