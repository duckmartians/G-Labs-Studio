# G-Labs Studio — Webhook API Integration Guide

> Audience: developers, technical integrators, and AI agents.
> Goal: everything needed to integrate the local Webhook REST API correctly —
> endpoints, auth, request/response schemas, models, parameters, error handling,
> and the async (submit → poll → download) workflow.

This document describes the API exposed by the **Webhook** tab of the G-Labs
Studio desktop app (v5.0.3+; the model catalogue `/api/models` and the OpenAI-compatible
`/v1/*` API need a build newer than 5.0.6). It lets external tools (n8n, Make.com, custom
scripts, AI agents) drive image (Flow, Google Pics, Meta Muse, Dreamina) / video (Veo, Omni Flash, Google Vids, Meta Muse, Dreamina) / Grok /
Meta AI / OpenAI generation — and local image upscaling — over a simple REST API.

---

## Index - read only what you need

This document is long; you do not need all of it. Find your task on the left and read the section on the right
(search for the section heading).

**By how you connect**

| You want to | Read |
|---|---|
| Let an AI agent use G-Labs as ready-made tools (MCP) | "MCP - connect an AI agent with one prompt" |
| Call REST from a script, n8n, Make | "Quick start", then §2 (auth), §4 (submit → poll → download) |
| Use an OpenAI-compatible library / tool | §12 |
| See every endpoint | §3 |

**By platform (page in the app)**

| Platform | Endpoint | Read |
|---|---|---|
| Flow Image, Google Pics, Meta Muse (image), Dreamina (image) | `POST /api/image/generate` | §5.1 |
| Flow Video (Veo, Omni), Google Vids, Meta Muse (video), Dreamina (video) | `POST /api/video/generate` | §5.2 |
| Grok Imagen | `POST /api/grok/generate` | §5.3 |
| Meta Vibes | `POST /api/meta/generate` | §5.4, §6.2 |
| GPT Image | `POST /api/openai/generate` | §5.5 |
| Image Upscaler | `POST /api/upscale/generate` | §5.6 |
| Flow Agent | `POST /api/agent/chat` | §5.12 |
| Remove background, split an image into layers (Flow) | `POST /api/image/generate`, `mode` `remove_background` / `split_layers` | §5.13 |
| Extend a video (Flow), voice list | `POST /api/video/generate`, `mode` `extend`; `GET /api/voices` | §5.13 |
| Character library, pre-upload | `/api/characters`, `/api/preupload` | §5.8, §5.9, §6.3 |

**By question**

| Question | Read |
|---|---|
| Which models exist and what are their limits | §5.7, `GET /api/models` in §7 |
| How to send reference images, what `@tag` is | §6, §6.1 |
| What responses and task statuses look like | §7 |
| A task failed: what the error code means, whether to retry | §8 |
| Limits by plan / account tier, concurrency | §9 |
| Runnable examples (cURL, Python, JavaScript, PowerShell) | §10 |
| Quick check before handing over | §11 |
| See / change proxies (library, per-account proxy) | §5.10 |
| Run a task on one chosen account | §5.11 |

---

## For AI agents - read this first

> **MCP (from version 6.0.9, build of 5 Dec 2026):** to use G-Labs as ready-made tools inside your agent (no hand-written HTTP), see
> [MCP - connect an AI agent with one prompt](#mcp---connect-an-ai-agent-with-one-prompt).

You are an AI agent (Antigravity, Claude Code, Cursor, Codex...) and the user sent you this link? This section is
enough to start; the numbered sections below are the detailed reference.

- **Read the full text from a local file.** This document is long. Web tools often return a summary or a truncated
  page, so download this whole Markdown file from GitHub into your working folder (the link the user sent, raw
  file content) and read and look things up there whenever you need a field or an error code.
- **You need two things: the port (default `8765`) and the API key** from the app's Webhook API page. When you run
  **on the same machine as the app** and the user agrees, read both from the app's config file (fields `port` and
  `api_key`) instead of copying by hand: Windows `%APPDATA%\G-Labs Studio\webhook_config.json`, macOS
  `~/Library/Application Support/G-Labs Studio/webhook_config.json`. If you cannot read it, ask the user; never
  guess. Use the key only to call the app on this machine; do not print it or send it anywhere else.
- **This document only explains how to call the app.** What to make, in which style, in which order is the user's
  direction. Do not generate anything until asked (every generation spends the user's account quota).

**How to work**

1. `GET /api/health` (no key) tells you the app is open and the Webhook server is on. Cannot connect → ask the user
   to open G-Labs Studio, go to the Webhook API page and start the server.
2. `GET /api/models` lists the models **usable on this machine** with each one's limits: how many reference
   pictures and how they are bound (`reference_binding`: `tag` or `position`), `modes`, ratios, resolutions,
   lengths, and what needs a higher account tier (`requires`). Read it before choosing a model; never assume a
   limit (§5.7, §7). The catalogue has no prices: do not state a price or a credit number.
3. `POST /api/<endpoint>/generate` → `task_id` → `GET /api/status/<task_id>` every 3-5 s until `completed` or
   `failed` → download each link in `results` (§4). Video can take many minutes: wait with **one long-running
   command**, not one call per poll.
4. Use only the fields in §5. Google Vids, Google Pics, Meta Muse and Dreamina reject wrong values with a named
   `400` (§8); they do not fall back to defaults.

**Tips when you run on the same machine as the app (the usual case)**

- Reference pictures / videos: send `{"path": "D:/path/to/picture.png"}` instead of base64 (§6). Absolute path.
- Write the JSON body to a **UTF-8 file** and send that file (`curl --data-binary @body.json`, or read the bytes in
  PowerShell). JSON with quotes or non-ASCII text pasted into a command line breaks easily.
- Write **one small reusable script** (submit → wait → download, one body file per picture or clip) at the start
  instead of typing each call by hand. Windows needs nothing installed: PowerShell sample in §10.4; Python in §10.2.
- Do not regenerate a result you already downloaded. Fix and rerun the one item that failed, never the whole batch.
- `429` or "No active accounts" = the app's accounts for that provider cannot run it now: tell the user, do not
  retry in a loop. Each provider (Flow, Google, Dreamina, Grok, Meta, ChatGPT) uses its own accounts, added by the
  user inside the app.

**Keeping characters consistent (the app's mechanisms, details in §6)**

- A reference picture with a `name` is called in the prompt as `@name`, placed **inside the sentence, where the
  thing it shows belongs** (`"@lan walks through @market"`), for models bound by `tag` (§6.1). Models bound by
  `position` use pictures in order and `@name` does nothing.
- The app's character library: add with `POST /api/characters` (§5.8), use with `@Name` in the prompt plus
  `"use_characters": true` (§6.3). A taken name returns `409`: choose another name, never overwrite a character the
  user already had.
- Video from pictures: `mode` `start_image` (first frame), `start_end_image` (first + last frame), `components`
  (built from reference pictures). Which model has which mode: `/api/models` and §5.2.

---

## Quick start

1. In the app: the **MCP & REST API** page (formerly Webhook API) → **Start Server**. Copy the **port** (default `8765`) and the **API key**.
2. Check that the server answers (no key needed):
   ```bash
   curl http://127.0.0.1:8765/api/health
   ```
3. See the models you can use, with their limits:
   ```bash
   curl http://127.0.0.1:8765/api/models -H "X-API-Key: YOUR_API_KEY"
   ```
4. Ask for an image. The answer is a `task_id`, not the image itself:
   ```bash
   curl -X POST http://127.0.0.1:8765/api/image/generate -H "Content-Type: application/json" \
     -H "X-API-Key: YOUR_API_KEY" -d '{"prompt": "a cat wearing sunglasses", "model": "nano_banana_2"}'
   ```
5. Ask for the status every few seconds until `"status": "completed"`, then download each link in `results`:
   ```bash
   curl http://127.0.0.1:8765/api/status/<task_id> -H "X-API-Key: YOUR_API_KEY"
   curl -o cat.png "<a link from results>"
   ```

Already using an OpenAI library or tool? Point it at `http://127.0.0.1:8765/v1` and go to §12.
Read next: the request fields of each page (§5), reference images and `@tag` (§6), errors (§8),
complete cURL / Python / JavaScript examples (§10).

---

## MCP - connect an AI agent with one prompt

> Available from version 6.0.9 (the build of 5 Dec 2026; a 6.0.9 installed before that date needs a re-download). In the app: the **MCP & REST API** page (formerly Webhook API).

G-Labs Studio ships an **MCP server** (Model Context Protocol) on top of the REST server: same port, same API key,
same queue. An AI agent (Claude Code, Codex, Cursor, Claude Desktop...) connects and gets 24 tools to generate images
and videos, upscale images and fetch results, without writing a single HTTP call. The REST API in the numbered
sections below is unchanged; MCP is another way to reach the same work.

| | |
|---|---|
| Endpoint | `http://127.0.0.1:8765/mcp` (Streamable HTTP, one `POST` per call) |
| Auth | `Authorization: Bearer YOUR_API_KEY` or `X-API-Key: YOUR_API_KEY` |
| Requirements | The server is running (MCP always runs with it), same plan as REST (see §9) |
| Protocol versions | `2026-07-28` (no handshake) and the older `2025-11-25`, `2025-06-18`, `2025-03-26`, `2024-11-05` |

### Install with one prompt

In the app, open the **MCP & REST API** page, pick your agent in the **Connect to** row, click **Copy** and paste it
into the agent. The prompt looks like this:

```text
Set up the G-Labs Studio MCP in Claude Code for me: read the instructions at http://127.0.0.1:8765/mcp/setup?key=YOUR_API_KEY and follow them.
```

The agent downloads that page, registers the MCP server in itself and can use it in the same session. After that,
just say what you want, for example:

```text
Use G-Labs to generate 1 image with the Nano Banana 2.1 model of Flow Image, aspect ratio 16:9, showing a red fox standing on a snowy hill at sunrise, then give me the file path
```

`GET /mcp/setup?key=...` returns a Markdown page written for agents: the command / config block for each client, a
table of the models that can run right now by platform, and how to call the server over HTTP before the agent is
restarted. The page prints the real API key, so it is served only with the correct key (in the `key` parameter or in a
header as above); a wrong key gets `401`.

### Manual install

Use this when the agent cannot run commands or edit files itself. Replace `YOUR_API_KEY` and the port.

**Claude Code** - run one command:

```bash
claude mcp add --transport http --scope user glabs http://127.0.0.1:8765/mcp --header "Authorization: Bearer YOUR_API_KEY"
```

**Codex** - add to `~/.codex/config.toml`:

```toml
[mcp_servers.glabs]
url = "http://127.0.0.1:8765/mcp"
http_headers = { "Authorization" = "Bearer YOUR_API_KEY" }
```

**Cursor** - add to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "glabs": {
      "url": "http://127.0.0.1:8765/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

**Claude Desktop** - add to `claude_desktop_config.json` (Windows: `%APPDATA%\Claude\`, macOS:
`~/Library/Application Support/Claude/`). That file only takes command-type servers, so it goes through the
`mcp-remote` bridge (Node.js required). Quit Claude Desktop completely and reopen it.

```json
{
  "mcpServers": {
    "glabs": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "http://127.0.0.1:8765/mcp", "--header", "X-API-Key:YOUR_API_KEY"]
    }
  }
}
```

If the server listens on an address other than `127.0.0.1` (local network), append `"--allow-http"` to `args`.

### The nine tools

| Tool | What it does | REST equivalent |
|---|---|---|
| `list_models` | Models that can run now, with ratios, resolutions, durations, modes | `GET /v1/models` |
| `list_accounts` | Which platforms have usable accounts and how many jobs run at once | `GET /api/accounts` |
| `list_characters` | The character library (`@name` in a Flow prompt) | `GET /api/characters` |
| `generate_image` | Generate images, wait, return file paths + a preview | `POST /api/*/generate` |
| `generate_video` | Generate a video, return the `task_id` at once | `POST /api/*/generate` |
| `upscale_image` | Upscale one image with the local Real-ESRGAN engine | `POST /api/upscale/generate` |
| `get_task` | Status of a task and its result files | `GET /api/status/{task_id}` |
| `list_tasks` | Recent tasks | `GET /api/tasks` |
| `stop_task` | Stop **one** pending / running task | `POST /api/stop/{task_id}` |

Four tools edit images and videos you already have and list voices (since 6.3.3, details in §5.13):

| Tool | Use | REST equivalent |
|---|---|---|
| `remove_background` | Remove the background of one image, transparent PNG. `image_path` (required), `note` | `POST /api/image/generate`, `mode: "remove_background"` |
| `split_image_layers` | Split one image into layers. `image_path` (required), `format` (`png` / `svg`), `note` | `POST /api/image/generate`, `mode: "split_layers"` |
| `extend_video` | Extend a Flow video made earlier. `clip_id`, `prompt` (required), `seconds`, `video_index`, `reference_images` | `POST /api/video/generate`, `mode: "extend"` |
| `list_voices` | The voices of Flow Video and how to give one to a character | `GET /api/voices` |

Four tools drive **Flow Agent** (since 6.3.3, details in §5.12):

| Tool | Use | REST equivalent |
|---|---|---|
| `agent_accounts` | Which accounts are free / busy, deep thinking quota | `GET /api/agent/accounts` |
| `agent_send` | Give one account a job, continue a chat, approve a plan | `POST /api/agent/chat` |
| `agent_answer` | Answer its questions, approve spending credits | `POST /api/agent/answer/{task_id}` |
| `agent_sessions` | List sessions / read one | `GET /api/agent/sessions` |

`get_task` follows an agent turn and returns as soon as the agent waits for an answer.

Main parameters:

- `generate_image`: `prompt`, `model` (required); `aspect_ratio`, `count` (1-4; since 6.3.0 Google Flow, Google Pics, Meta Muse, Dreamina,
  Meta Vibes and Grok make them in **one** task; models that take one image per call and ChatGPT still run one task
  per image), `reference_images`
  (file paths), `character_image` / `scene_image` / `style_image` (since 6.3.0, Meta Vibes only: path of the
  character / scene / style image; not together with `reference_images`), `upscale` (`"2K"`, `"4K"`; `"8K"` only on models that list it, e.g. `flow/nano_banana_3`), `mode`, `options`, `wait_seconds`, `preview`.
- `generate_video`: `prompt`, `model` (required); `aspect_ratio`, `resolution`, `seconds`, `start_image`,
  `end_image` (Flow, Meta Vibes and, since 6.3.0, Dreamina and Grok models; needs `start_image`), `count` (since
  6.3.0: videos per call, default 1; more than 1 only where the model lists `counts`: Google Flow, Meta Muse,
  Dreamina, Meta Vibes), `reference_images` (needs `mode`), `reference_videos` (since 6.3.0: list of absolute paths;
  Meta Muse and Dreamina take several, Google Flow Omni Flash and Google Vids take exactly one), `reference_audios`
  (since 6.3.0: list of absolute paths; Meta Muse and Dreamina), `mode`, `options`, `wait_seconds`.
- `upscale_image`: `image_path` (required); `model`, `scale` (2-8), `format`, `options`, `wait_seconds`, `preview`.
- `get_task`: `task_id` (required); `wait_seconds`, `preview`.

`tools/list` returns the full schema of every tool.

**Proxy tools (since 6.2.0).** Seven more tools work on the Proxy library (§5.10): `list_proxies` (read-only: the
library, which account uses which proxy, the verification-browser proxies; passwords are never returned),
`add_proxies`, `update_proxy`, `remove_proxy`, `check_proxies`, `set_account_proxy`, `set_auth_browser_proxies`.
The six write tools are allowed unless the user unticked **Allow proxy control via Webhook / MCP** in the app (on by
default); when it is off they answer with that instruction. Nothing switches proxies on its own; change them only when the user asks.

### Picking a model: name + platform

`model` is an `id` from `list_models` (e.g. `flow/nano_banana_2`, `flow/veo_31_lite`). Each model also carries a
`platform` field with the name of its page in the app:

| `platform` | Type |
|---|---|
| Flow Image | image |
| Flow Video | video |
| Google Pics | image |
| Google Vids | video |
| Meta Muse | image, video |
| Grok Imagen | image, video |
| Meta Vibes | image, video |
| GPT Image | image |
| Dreamina | image, video |
| Image Upscaler | image upscale |

The same model name can exist on several platforms (e.g. Nano Banana 2.1 is on both Flow Image and Dreamina), so
name both: "Nano Banana 2.1 of Flow Image". `list_models` takes `type` (`image` / `video` / `upscale`) and `provider`
(a platform name as above, or a code such as `google-flow`, `grok`...) as filters.

### How the tools answer

- **Results are file paths on the computer** (`files`) plus `/api/files/...` links (`urls`). A finished image also
  comes with a small preview so the agent can look at it; turn it off with `preview: false`.
- **One call waits at most 50 seconds.** `generate_image` waits 45 seconds by default, `generate_video` 10 seconds,
  `get_task` 40 seconds. If the work is not done, the tool returns `status: "pending"` / `"running"` with the
  `task_id`; call `get_task` until it is `completed` or `failed`. A larger `wait_seconds` still waits 50 seconds.
- **Input images are absolute paths on the computer running the app** (`reference_images`, `start_image`,
  `end_image`, `image_path`). MCP does not take base64; to send an image from another machine use REST.
- **Fixable errors** (missing parameter, unknown model, invalid ratio, plan too low, failed task) come back in the
  result with `isError: true` and a sentence saying what to change. Task error codes are the same as REST (§8).
- **`options`** passes advanced REST fields (§5) into the request. It cannot set what the tool has its own
  parameters for: prompt, model, input images, count, length.
- **Every generation spends account quota.** The generating tools are marked as having side effects, so an agent
  in ask-first mode will request approval; read-only tools run straight away.

### Calling it over plain HTTP

No MCP client needed: each call is one JSON-RPC `POST` to `/mcp`, with no handshake.

```bash
curl -s http://127.0.0.1:8765/mcp -H "Authorization: Bearer YOUR_API_KEY" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"list_models","arguments":{"type":"image"}}}'
```

The answer is JSON: `result.content[0].text` holds the tool's own JSON. `{"jsonrpc":"2.0","id":1,"method":"tools/list"}`
returns the tool list with parameter schemas.

### Safety

- Only requests with the correct API key are served. By default the server listens on `127.0.0.1` only.
- A request carrying the `Origin` header of a domain name (a web page open in a browser) is refused with `403`;
  only `localhost` and IP addresses of this computer / the local network are accepted.
- No tool deletes files, changes settings or touches accounts. `stop_task` stops exactly one task by `task_id`.

### Troubleshooting

| Symptom | Usual cause |
|---|---|
| The agent cannot connect | The server is off or the port is wrong |
| `401` | Wrong API key, or a new key was just generated: copy the prompt again and reinstall |
| Installed but the agent shows no tools | Restart the agent (Claude Desktop must be fully quit) |
| A tool says the MAX plan is required | The current plan does not include MCP / REST API |
| "The operation timed out" | The agent cut the call; call `get_task` again with the `task_id` you have |

---

## 1. Overview & key concepts

- **MAX plan required.** The Webhook server only starts on a **MAX**-tier license.
- **Bind address (default loopback).** The API runs on `http://<host>:<port>`. By
  default `host` is `127.0.0.1` (this machine only). You can change it in the
  Webhook tab: set `0.0.0.0` (all interfaces) or a specific **LAN IP** so other
  machines on your network can reach it. Do **not** use `127.0.0.0` — that is the
  loopback *network* address and nothing can connect to it. For access over the
  internet you still need your own tunnel/reverse proxy. For LAN access, also allow
  the port through the OS firewall.
- **Default port:** `8765` (configurable in the Webhook tab).
- **You must start the server.** Open the app → **Webhook** tab → **Start**. The
  tab also shows the **API key**, lets you change the host / port / regenerate the
  key, and has an **Auto-start** option to launch the server when the app opens.
- **Asynchronous by design.** Generation takes time, so the API is
  **submit → poll → download**:
  1. `POST` a generate request → get a `task_id` immediately (HTTP `202`).
  2. `GET /api/status/{task_id}` repeatedly until `status` is `completed` or `failed`.
  3. On `completed`, download the files from the returned `results` URLs.
- **Two API styles, same engine.** Besides `/api/*` (submit → poll → download, above), the server
  speaks the **OpenAI format** on `/v1/*` (§12) - like Gemini or DeepSeek's "OpenAI-compatible" APIs, an
  OpenAI client library or tool only changes its base URL. Both share the queue, accounts and limits.
- **Concurrency.** The server accepts many requests at once. Up to **10 tasks are
  parsed concurrently**; how many then *generate* at once follows your account count: every
  account-based endpoint (Image/Video, Meta AI, OpenAI, Grok, Google Vids, Google Pics, Meta Muse, Dreamina)
  runs at most **usable accounts × the server's per-account job count** (today 5, MAX plan only).
  Grok in extension mode counts as 1 account. Google Vids, Google Pics, Meta Muse and Dreamina wait for a
  free slot (Meta Muse and Dreamina up to 900 s), and Upscale runs **one at a time** (a single GPU — see §5.6).
- **Per-account limit (since 6.0.0).** On every account-based endpoint, one account never runs more than the
  server's per-account job count (today 5; Grok 4), including when a task moves to another account to retry.
  A full account is skipped for one with room; when every usable account is full the task **waits** for a
  free slot. Meta AI and OpenAI wait up to 3 hours, then fail with `503 NO_FREE_SLOT`;
  Image/Video (Flow) wait until a slot frees. Before 6.0.0, Image/Video, Meta AI and OpenAI only capped the
  total and handed jobs out round-robin, so one account could carry more than its share.
- **Delay between requests (since 6.0.0).** The Webhook tab has a **Delay between requests** box: the pause
  between two consecutive job *starts* on the same platform. Options: **Immediately** (2-3 s, the default),
  `5-10s`, `10-20s`, `20-30s`, `30-60s`, `60-90s`, `90-120s`; each pause is picked at random inside the range.
  - It applies **per platform** (Flow Image, Flow Video, Meta AI, OpenAI, Grok, Google Vids, Google Pics,
    Meta Muse and Dreamina each have their own line), and not to Upscale.
  - It is an app setting, **not** a request field: no API parameter changes it. The choice is saved and
    reused the next time the app opens.
  - A task waiting for its turn stays `pending`; a long delay with a burst of requests means a long queue
    (for example `90-120s` with 10 requests is about 15-20 minutes before the last one starts). Size your
    client-side timeout accordingly.
  - A change made mid-run applies to requests that arrive afterwards; requests already scheduled keep their
    time. Flow Image picks up the new delay once the current run finishes and a new one starts.
  - **Slot wait follows the delay:** the "up to 15 minutes" (900 s) limits quoted per endpoint apply with
    **Immediately**. With a longer delay a task may wait for a slot for up to **3 hours** before
    `503 NO_FREE_SLOT`, because an account slot stays held during the delay pause as well.
  - If you hit Google's too-fast errors (`USER_REQUESTS_THROTTLED` / `TOO_MUCH_TRAFFIC`), raise the delay.
  - Before 6.0.0 this pause was a fixed 1-3 s and could not be changed.
- **Generation runs on the app's logged-in accounts.** Image/Video use the
  Google (Flow/Veo) accounts configured in the app; Grok uses the Grok accounts of
  Settings → Grok (or the grok.com tab through the extension when the Extension run mode is
  chosen, see §5.3); **Meta AI** uses a logged-in Meta (vibes.ai) account;
  **OpenAI (GPT Image)** uses a logged-in ChatGPT/OpenAI account; **Google Vids**
  (`omni_vids`) and **Google Pics** (`nano_pics`) use the Google accounts of Settings →
  Google Accounts; **Meta Muse** (`meta_muse`) uses the Muse accounts of Settings → Muse
  accounts (muse.ai, Meta account login); **Dreamina** (`dreamina`) uses the Dreamina accounts of
  Settings → Dreamina accounts (CapCut). If no
  eligible account is available, the task fails (see error table). The app must be
  running with those accounts logged in & enabled.

---

## 2. Authentication

All endpoints **except** `GET /api/health` and `GET /api/files/{filename}` require
an API key, sent as an HTTP header:

```
X-API-Key: <your-api-key>
```

- The key is generated by the app (32-byte URL-safe token) and shown in the
  **Webhook** tab. You can regenerate it there.
- Missing/invalid key → `401 {"error": "Invalid or missing API key"}`.
- The OpenAI-compatible routes (`/v1/*`, §12) also take `Authorization: Bearer <your-api-key>` - what
  OpenAI clients send - and answer errors in the OpenAI shape:
  `401 {"error": {"message": "Invalid or missing API key", "type": "authentication_error", "code": "invalid_api_key"}}`.

CORS is enabled (`Access-Control-Allow-Origin: *`), and `OPTIONS` preflight is
handled, so browser-based clients work.

---

## 3. Endpoints

| Method | Path | Auth | Purpose |
|--------|------|:----:|---------|
| `GET`  | `/api/health` | ❌ | Server health / uptime / queue counts |
| `POST` | `/api/image/generate` | ✅ | Queue an **image** generation task (Flow, or Google Pics with `model: "nano_pics"`, Gemini with `model: "gemini"`, Meta Muse with `model: "meta_muse"`, or Dreamina with `model: "dreamina"`) |
| `POST` | `/api/video/generate` | ✅ | Queue a **video** generation task (Veo / Omni Flash / Google Vids, Gemini with `model: "gemini"`, Meta Muse with `model: "meta_muse"`, or Dreamina with `model: "dreamina"`) |
| `POST` | `/api/grok/generate`  | ✅ | Queue a **Grok** image/video task |
| `POST` | `/api/meta/generate`  | ✅ | Queue a **Meta AI** image/video task |
| `POST` | `/api/openai/generate` | ✅ | Queue an **OpenAI GPT Image** task (the server's default model, today GPT-6 Luna) |
| `POST` | `/api/upscale/generate` | ✅ | Upscale an image with the **local Real-ESRGAN** engine |
| `POST` | `/api/agent/chat`, `/api/agent/answer/{task_id}` | ✅ | Give **Flow Agent** a job / answer the agent (§5.12) |
| `GET`  | `/api/agent/accounts`, `/api/agent/sessions[/{id}]` | ✅ | State of every account / sessions of **Flow Agent** (§5.12) |
| `GET`  | `/api/status/{task_id}` | ✅ | Poll task status; returns result or error |
| `GET`  | `/api/result/{task_id}` | ✅ | Get result (only once `completed`) |
| `GET`  | `/api/files/{filename}` | ❌ | Download a generated output file |
| `GET`  | `/api/tasks` | ✅ | List the 50 most recent tasks |
| `GET`  | `/api/accounts` | ✅ | **Usable accounts + thread capacity of every provider** (also `/v1/accounts`, since 6.0.4) - see §7 |
| `GET`  | `/api/models` | ✅ | **Model catalogue of every page** in the OpenAI format (also `/v1/models`, `/v1/models/{id}`) - see §7 |
| `POST` | `/api/stop` | ✅ | **Stop** every pending / running task — or one: `/api/stop/{task_id}` or body `{"task_id": "..."}`. Needs the API key only (no MAX check), so a client can always cancel. |
| `POST` | `/mcp` | ✅ | **MCP** server for AI agents: 24 tools on the same queue (see the MCP section) |
| `GET`  | `/mcp/setup?key=...` | ✅ | Instructions page for an agent to install the MCP itself (key in the `key` parameter or a header) |
| `GET`  | `/api/setup?key=...` | ✅ | Short REST quick start for an AI agent (**MCP & REST API** page → REST API block → the AI agent tab copies a ready prompt) |
| `POST` | `/v1/images/generations` | ✅ | **OpenAI-compatible** image generation (waits, returns `url` / `b64_json`) - see §12 |
| `POST` | `/v1/images/edits` | ✅ | **OpenAI-compatible** image edit from reference images (JSON or multipart) - §12 |
| `POST` | `/v1/videos` | ✅ | **OpenAI-compatible** video creation (returns a video object) - §12 |
| `GET`  | `/v1/videos`, `/v1/videos/{id}`, `/v1/videos/{id}/content` | ✅ | **OpenAI-compatible** video list / status / download - §12 |
| `DELETE` | `/v1/videos/{id}` | ✅ | **OpenAI-compatible**: stop a video and remove it from the list - §12 |
| `GET`  | `/api/characters` | ✅ | List the **character library** (§5.8) |
| `GET`  | `/api/voices` | ✅ | List the **30 voices** of Flow Video: `id`, `tag`, gender, tone, pitch (§5.13) |
| `GET`  | `/api/characters/{name}` | ✅ | One character (name is case-insensitive, URL-encoded) |
| `GET`  | `/api/characters/{name}/image` | ✅ | The character's picture (needs the API key too) |
| `POST` | `/api/characters` | ✅ | Add a character (name, picture, preset voice, notes) → `201` |
| `PUT` / `PATCH` | `/api/characters/{name}` | ✅ | Edit a character: rename (`new_name`), new picture, voice preset, notes |
| `DELETE` | `/api/characters/{name}` | ✅ | Delete a character and its picture |
| `POST` | `/api/characters/preupload` | ✅ | **Pre-upload** character pictures to your accounts (§5.9) → `202` + `task_id` |
| `POST` | `/api/preupload` | ✅ | **Pre-upload** reference images to your accounts (§5.9) → `202` + `task_id` |
| `GET`  | `/api/proxies` | ✅ | **Proxy library**: proxies, which account uses which, verification-browser proxies (§5.10, since 6.2.0) |
| `POST` | `/api/proxies` | ✅ | Add proxies (refused when the "Allow proxy control" switch is off, §5.10) |
| `PUT` / `PATCH` | `/api/proxies/{id}` | ✅ | Rename a proxy or replace its address |
| `DELETE` | `/api/proxies/{id}` | ✅ | Delete a proxy |
| `POST` | `/api/proxies/check` | ✅ | Test proxies in the background |
| `POST` | `/api/proxies/assign` | ✅ | Assign / remove / switch off / switch on the proxy of one account |
| `POST` | `/api/proxies/auth-browser` | ✅ | Set the proxies of the Flow verification browser |

Trailing slashes are tolerated (e.g. `/api/health/`).

**Stopping work.** A client that changes its mind (regenerate, wrong prompt, user pressed
cancel) should call `POST /api/stop` instead of letting the queue run on: every targeted task
is failed at once with `error_code 499` / `STOPPED_BY_CLIENT`, queued jobs never start, running
providers are told to stop, and a later result of a request that was already in flight at the
provider is discarded (that one request is still charged — an HTTP call can't be aborted).

---

## 4. The async workflow (step by step)

### Step 1 — Submit

`POST` to one of the generate endpoints (image / video / grok / meta / openai) with
a JSON body (see schemas in §5). Response is **HTTP 202**:

```json
{
  "task_id": "abc12345",
  "status": "pending",
  "message": "Image task queued for processing",
  "poll_url": "/api/status/abc12345"
}
```

> `task_id` is an 8-char hex string. Keep it to poll and fetch results.

### Step 2 — Poll status

`GET /api/status/{task_id}` (with the `X-API-Key` header). Possible `status`
values: `pending` → `running` → `completed` | `failed`.

**Running:**
```json
{ "task_id": "abc12345", "type": "image", "status": "running", "prompt": "a cat ...", "created_at": 1707782400.0 }
```

**Completed:**
```json
{
  "task_id": "abc12345",
  "type": "image",
  "status": "completed",
  "prompt": "a cat ...",
  "created_at": 1707782400.0,
  "results": ["http://127.0.0.1:8765/api/files/image_001.png"],
  "completed_at": 1707782460.0
}
```

**Failed:**
```json
{
  "task_id": "abc12345",
  "type": "image",
  "status": "failed",
  "prompt": "a cat ...",
  "created_at": 1707782400.0,
  "error_code": 429,
  "error": "Daily image quota exhausted (user@gmail.com)",
  "error_detail": "429: Daily image quota exhausted (user@gmail.com)"
}
```

> Suggested poll interval: every 3–5 seconds. Images usually finish in seconds to
> a couple of minutes; videos can take several minutes (the upstream service may
> queue them). A server-side watchdog fails tasks stuck with no result after a
> long timeout.

### Step 3 — Download results

`results` is an array of URLs like `http://<host>:<port>/api/files/<urlencoded-name>`.
The `<host>` matches the server's bind address, so a client that reached the server
on a LAN IP gets download links on that same IP (when bound to `0.0.0.0`, the server
advertises its primary LAN IP). `GET` each URL (no API key needed) to download the
raw bytes. `Content-Type` is set by file extension (`image/png`, `image/jpeg`,
`video/mp4`, …). The files are stored locally on the machine running the app.

**How many files come back (and at which resolution):**

- **Image, no `upscale`** → 1 file (the base image).
- **Google Pics** (`nano_pics`) → up to `keep` files (default 1; `keep: 0` = every image of
  the run, 3–9).
- **Image with `upscale`** → one file **per requested upscale resolution**, in
  ascending order — e.g. `["2K"]` → `[2K]`, `["2K","4K"]` → `[2K, 4K]`. The base
  (non-upscaled) image is **not** included when `upscale` is requested.
- **Video** → one file **per produced resolution** — e.g. `["720p","1080p"]` →
  up to 2 files.
- **Grok** → always exactly 1 file.
- **Meta AI** → `count` files (1–4): `count` images (one batch) or `count` video clips.
- **OpenAI** (GPT Image) → always exactly 1 file.
- **Google Vids** (`omni_vids`) → exactly 1 file at the requested resolution; an
  `omni_vids` `upscale` task → 1 file (the 1080p clip).
- **Meta Muse** (`meta_muse`) → `count` files: images (JPG, 1–4) or videos (MP4, 1–2); fewer only
  when the run stopped / failed after some files were saved (`meta.partial`).
- **Dreamina** (`dreamina`) → `count` files (images or videos, default 1); fewer only when the run
  stopped / failed after some files were saved (`meta.partial`).
- **Upscale** → always exactly 1 file (one image in, one image out).

(So `len(results)` and their order match the resolutions you asked for.)

---

## 5. Request body schemas

All bodies are JSON. `prompt` is **required** for every generation endpoint; an
empty/missing prompt fails the task with `Missing required field: prompt`. The one
exception is `/api/upscale/generate` (§5.6), which takes an image and no prompt. Upscaling an existing clip, removing a background and
splitting an image into layers (§5.13) need no prompt either.

**Body size cap: 50 MB** on every endpoint. Base64 inflates binary data by ~4/3, so
roughly 37 MB of raw image data fits in one request. Over the cap the `POST` itself
returns `413` — the task is never created. Sending many large reference images in one
request is the usual way to hit it.

### 5.1 Image — `POST /api/image/generate`

| Field | Type | Required | Default | Notes |
|-------|------|:--------:|---------|-------|
| `prompt` | string | ✅ | — | Image description. |
| `model` | string | ❌ | `nano_banana_2` | One of `nano_banana_3` (from 6.1.4), `nano_banana_2`, `nano_banana_2_lite`, `nano_pics`, `gemini`, `meta_muse`, `dreamina`. Unknown → `nano_banana_2`. Google closed Nano Banana Pro on 2026-12-22: the id `nano_banana_pro` is gone, and sending it runs `nano_banana_2` like any unknown id - move to `nano_banana_3`. **`nano_pics`** = Google Pics, with its own fields (`mode`, `keep`, `remove_logo`) and strict validation — see the Google Pics note below. **`meta_muse`** = Meta Muse, with its own fields (`mode`, `count`) and strict validation - see the Meta Muse note below. **`dreamina`** = Dreamina (CapCut), with its own fields (`dreamina_model`, `mode`, `resolution`, `count`, `quality`) - see the Dreamina note below. Live list with each model's limits: `GET /v1/models` (§5.7). |
| `aspect_ratio` | string | ❌ | `1:1` | Flow models take 14 ratios: `16:9`, `9:16`, `1:1`, `3:4`, `4:3`, `3:2`, `2:3`, `5:4`, `4:5`, `21:9`, `4:1`, `8:1`, `1:4`, `1:8`. The ratios each model can use: `aspect_ratios` in `GET /v1/models` (§5.7). Unknown → `1:1`. |
| `reference_images` | array | ❌ | `[]` | Up to **10** base64 images (see §6). Each image may include a `name` to bind it via `@name` in the prompt (§6.1). |
| `upscale` | array | ❌ | `[]` | Any of `"2K"`, `"4K"`, `"8K"`. **4K and 8K require an ULTRA account** and a model that supports upscaling. **`"8K"` is only for `nano_banana_3`** (app 6.1.4+); other models drop it. Invalid values are dropped. **Nano Banana 3 has native resolutions:** without `upscale` the image is generated at native 1K; with `"2K"` it is generated natively at 2K (no upscale call, counted against the native 2K limit, not "2K Upscale"); `"4K"` / `"8K"` are upscaled from that native 2K image. An account without a Google AI plan cannot generate native 2K, so there the app generates 1K and upscales to 2K as with the other models. |
| `remove_logo` | bool | ❌ | (the app's logo switch) | **Flow models** (since 6.3.0): logo removal for **this request only**. `true` removes, `false` keeps; omitted or `null` → follows the app's logo switch as before. `"true"` / `"false"` and `1` / `0` are accepted too; anything else → `400 INVALID_FIELD`. `nano_pics` and `dreamina` read this field in their own way (see the notes below). |
| `keep_original` | bool | ❌ | `false` | **Flow models** (since 6.3.0): sent together with `upscale`, `results` also carries the **original image** (first) in addition to the upscaled sizes, like ticking the 1K box on the Flow Image page. No effect without `upscale`. A value that is not true / false → `400 INVALID_FIELD`. |
| `count` | int | ❌ | `1` | **Flow models** (since 6.3.0): images per request, an integer **1-4**; the images are generated in parallel in **one** task and every file is returned in `results` (with `upscale` / `keep_original`: every requested size for each image). A completed task carries `meta.count` (images returned) and `meta.partial: true` when fewer than asked came back (some images failed); if every image fails the task fails with the first image's error. Files of images 2-4 end in `_s2` / `_s3` / `_s4`. Out of range → `400 INVALID_COUNT`. `nano_pics` (`keep`), `meta_muse` and `dreamina` have their own count (see each provider's note). |
| `thinking_level` | string | ❌ | `high` | Thinking level of **Nano Banana 2.1** (`nano_banana_2`) and **Nano Banana 3** (`nano_banana_3`): `low`, `medium`, `high` - the same control as Thinking level on the Flow Image page. Missing or invalid → `high`. Flow describes the three levels as "Quick and efficient" / "Balanced depth" / "Extra thorough". Other models ignore this field; a model that takes it lists `thinking_levels` in `GET /v1/models` (§5.7). Available from 6.0.3 (older builds send no level, so Google applies its own default). |
| `use_characters` | bool | ❌ | (app switch) | Use (`true`) or ignore (`false`) the **character library** for **this task only** - the app's global Characters switch is not changed and other tasks / app runs are not affected. Omitted or `null` → follows the switch (the behaviour before this field existed). Exception: `nano_pics` and `meta_muse` use characters **only with an explicit `true`** - the switch alone does not apply to them (§6.3). Not a boolean → `400 INVALID_FIELD`. |
| `auto_fix_prompt` | bool | ❌ | `true` | When the server blocks the request because of the **prompt** (celebrity, sensitive content, minor, copyright...), the app asks an LLM to rewrite it and runs again, at most 2 times, while the task stays `running` (Flow models; **from version 6.0.8** also Google Vids `omni_vids`, Google Pics `nano_pics`, Meta Muse `meta_muse`, Dreamina `dreamina` and OpenAI `POST /api/openai/generate` - these services only report a generic refusal, not whether the prompt or an image caused it, so the app still tries a prompt rewrite and, if an image was the cause, the task ends `failed` as before after 2 tries; needs PLUS+ and Settings → LLM assistant turned on). Blocked **reference / input images** are never rewritten. `false` → fail right away with the original 400 (for clients that rewrite prompts themselves). A rewritten task adds `prompt_rewrites`, `original_prompt`, `final_prompt` to `/api/status` and `/api/result` (`prompt` stays what you sent). Not a boolean → `400 INVALID_FIELD`. |

```json
{
  "prompt": "a modern minimalist house, golden hour",
  "model": "nano_banana_3",
  "aspect_ratio": "16:9",
  "reference_images": ["data:image/png;base64,iVBORw0KGgo..."],
  "upscale": ["4K"]
}
```

> If `upscale` is requested and the requested resolution cannot be produced (e.g.
> 4K quota exhausted), the task is reported **failed** with the reason — it does
> **not** silently return the lower-resolution base image.

> **Automatic model switch when the limit is reached (Flow: `nano_banana_3`, `nano_banana_2`,
> `nano_banana_2_lite`)** - with the "Switch model when the limit is reached" switch on (Flow Image page → Advanced
> settings; it also applies to the Webhook): if the request's model has used up its daily limit on every account,
> the app generates with a model from another limit (Nano Banana 3 ⇄ Nano Banana 2.1; Nano Banana 2 Lite → Nano
> Banana 3) instead of returning `429`. The status response then carries `meta`:
> `{"model": "<model actually used>", "model_requested": "<model you sent>", "model_fallback": true}`. No switch,
> no `meta`. Every limit used up → `429` as before. Switch off → the request's model is always used.

> **Google Pics (`model: "nano_pics"`)** — Google's image generator (docs.google.com/images), run
> on the **Google accounts** of Settings → Google Accounts (the same accounts as Google Vids;
> PLUS/MAX). Same endpoint, its own fields and rules:
> - `mode` (case-insensitive, optional): `text_to_image` or `image_to_image` (aliases `t2i` /
>   `i2i`). Omitted → `image_to_image` when `reference_images` are sent, else `text_to_image`.
>   Anything else → `400 INVALID_MODE`; `image_to_image` without an image →
>   `400 MISSING_REFERENCE`; `text_to_image` ignores any image sent.
> - `reference_images`: **1–14** images (base64 or `path`, §6), positional — Google Pics has **no
>   `@tag`** binding, `name` / `category` are ignored. More than the server limit (14) →
>   `400 TOO_MANY_REFERENCES` (never silently dropped).
> - **Library characters** (only with `use_characters: true` in the request - the app switch alone
>   does not apply here): every character the prompt names - same rule as the Google Pics page: the
>   character's name plays the file name in the reference auto-match, following the global match
>   mode (General settings) - is added as a reference image **after your images**, only into the
>   free slots (never over the 14 limit, never a `TOO_MANY_REFERENCES`). An image **you sent** whose
>   `name` (file stem) equals the character's name wins. With `mode` omitted, a matched character
>   turns the request into `image_to_image`; an explicit `text_to_image` never adds characters.
> - `aspect_ratio`: one of the server list — today `16:9, 9:16, 1:1, 4:3, 3:4, 3:2, 2:3, 5:4, 4:5,
>   21:9` (the Webhook tab's model table shows the live list). Default `1:1`. Anything else →
>   `400 INVALID_ASPECT_RATIO` (no silent fallback, unlike the Flow models).
> - `keep`: how many images of the run to return. Google returns **3–9 images per run**; `keep`
>   is an integer, one of `1`, `2`, `3`, `4` or `0` (= every image of the run). Omitted or `null`
>   → `1`. Anything else (including `true`, `2.7` or the string `"2"`) → `400 INVALID_KEEP`.
> - `remove_logo`: `true` removes the Gemini ✦ logo from every image (clean pixel restore, no
>   blur); `false` keeps the images exactly as Google made them. **Omitted** (or `null`) → follows
>   the **"Show Gemini logo"** switch of the Google Pics page (default: switch off = remove). Not a
>   boolean → `400 INVALID_FIELD`.
> - `upscale` is not supported (ignored).
> - **Quota:** one task = **one run = 1 unit** of the account's Pics quota, whatever the number
>   of images. The quota is read from Google (left / total), separate from the Vids seconds.
> - **Accounts:** an account is used when it is **ON** and its **Image** box is ticked in Settings
>   → Google accounts, and it has at least 1 Pics run left (an account whose quota was never read
>   is tried — the job reads it first). Each account takes at most the server's per-account
>   number of jobs at once. Rotation is round-robin with failover to the next account on an auth /
>   quota / rate-limit / upstream failure or when the account cannot use Google Pics; a dead
>   cookie is renewed from the account's profile first. A cookie that cannot be renewed switches
>   the account **OFF** (for Vids too). An account whose cookie works but that has no Google Pics
>   (refused even right after a renew) is only **skipped** — never switched off. Running out of
>   Pics runs never switches the account off either: with *Auto-disable accounts that hit their
>   limit* on, only its **Image** box is unticked; once the account's Pics reset time has passed
>   it is tried again and the box is ticked back — Google Vids keeps using it throughout. When
>   every usable account is busy the task goes back to `pending` and **waits** for a free slot
>   (up to 15 min), also after a failover.
> - **Result:** `results` = the kept images (PNG), `keep` files at most (fewer if a download
>   failed). A completed task also carries `meta`: `mode` (`t2i` / `i2i`), `aspect_ratio`,
>   `images` (files returned), `logo_removed` (how many of them the Gemini logo was actually
>   removed from — `0` with `remove_logo: false`), `account` (the Google account email) and
>   `partial: true` when the run stopped / failed after some images were already saved.
> - A refused prompt → `400 CONTENT_POLICY` (no quota spent, no retry on another account).

Google Pics example — image to image, 16:9, keep 2 images:

```json
{
  "prompt": "the same girl reading in a cozy cafe",
  "model": "nano_pics",
  "aspect_ratio": "16:9",
  "keep": 2,
  "reference_images": ["data:image/png;base64,..."]
}
```

> **Gemini (`model: "gemini"`, versions newer than 6.3.4)** - images made on gemini.google.com with the **Google AI Pro / Plus / Ultra
> accounts** of Settings → Google Accounts (their **Gemini** box on; needs PLUS/MAX). Gemini's limits are **separate** from Flow, Vids and Pics.
>
> - `mode`: `text_to_image` | `image_to_image`. Omitted → chosen from whether references are sent.
> - `aspect_ratio`: `16:9` (default), `9:16`, `1:1`, `4:3`, `3:4`. `resolution`: `2K` (default) | `1K`. Anything else → `400`.
> - `reference_images`: up to **10** images. **@tags work**: write `@name` with the file name / `name` of an image and the app tells Gemini which file it is.
> - `count`: images per task, `1`-`4` (default `1`), all in `results`. Each image is a separate Gemini request and uses its own share of the limit. A missing one is made by the next account; with no account left the task still completes with the ones that were made, and `meta.requested` / `meta.returned` give the asked and delivered counts. Anything else → `400 INVALID_COUNT`.
> - `remove_logo`: `true` / `false` for this task; omitted → the app's logo switch.
> - The app drives the real Gemini page in a hidden Chrome: up to 5 jobs per account at once, and the number of accounts running
>   together depends on memory (under 16 GB: 1, from 16 GB: 2, from 32 GB: 3). Extra tasks wait up to 900 s. An image takes about 1 minute.
> - `meta`: `mode`, `aspect_ratio`, `resolution`, `logo_removed`, `account`, `requested`, `returned`.

> **Meta Muse (`model: "meta_muse"`)** - Meta's Muse (muse.ai), run on the **Muse accounts** of
> Settings → Muse accounts (Meta account login; PLUS/MAX). Same endpoint, its own fields and rules.
> Muse is an AI agent: the prompt is sent as written, and the options below become words in the
> request.
> - `mode` (case-insensitive, optional): `text_to_image` or `image_to_image` (aliases `t2i` /
>   `i2i`). Omitted → `image_to_image` when `reference_images` are sent, else `text_to_image`.
>   Anything else → `400 INVALID_MODE`; `image_to_image` without an image →
>   `400 MISSING_REFERENCE`; `text_to_image` ignores any image sent.
> - `reference_images`: **1–10** images (server cap; the Muse image tool takes at most 10 images per call; base64 or `path`, §6), positional - Meta Muse has **no
>   `@tag`** binding, `name` / `category` are ignored. More than the server limit (14) →
>   `400 TOO_MANY_REFERENCES` (never silently dropped).
> - **Library characters**: same rule as Google Pics above (Meta Muse page match, free slots only,
>   your same-named image wins, `mode` omitted → `image_to_image` when a character matched, never on
>   `text_to_image`). Also for `image_to_video` on `/api/video/generate` (up to the video cap).
> - `aspect_ratio`: one of the server list - today `1:1, 16:9, 9:16, 4:3, 3:4, 3:2, 2:3, 21:9, 5:4,
>   4:5` (the Webhook tab's model table shows the live list). Default `1:1`. Anything else →
>   `400 INVALID_ASPECT_RATIO` (no silent fallback).
> - `count`: images per prompt, an integer from the server list - today `1`, `2`, `3`, `4`.
>   Omitted → `1`. `num_images` is accepted as an alias. Anything else (including `true` or the
>   string `"2"`) → `400 INVALID_COUNT`.
> - `upscale` and `remove_logo` are not supported (ignored) - Muse images carry no logo.
> - **Quota:** the account's Muse tokens (the weekly plan first, then bought tokens).
> - **Accounts:** an account is used when it is enabled in Settings → Muse accounts and has quota
>   left. Each account takes at most the server's per-account number of jobs at once (today 5).
>   Rotation is round-robin with failover to the next account not yet tried for this task on an
>   auth / quota / disabled / transient failure. When every usable account is busy the task
>   **waits** for a free slot (up to 15 min), then fails with `503 NO_FREE_SLOT`.
> - **Result:** `results` = `count` images (JPG). A completed task also carries `meta`: `mode`
>   (`t2i` / `i2i`), `aspect_ratio`, `count` (files delivered), `account` (the Muse account that
>   made them) and `partial: true` when the run stopped / failed after some images were already
>   saved.
> - The server lists (ratios, counts, max references) may change; the Webhook tab's model table
>   shows the current ones.

Meta Muse example - image to image, 16:9, 2 images:

```json
{
  "prompt": "the same girl reading in a cozy cafe",
  "model": "meta_muse",
  "mode": "image_to_image",
  "aspect_ratio": "16:9",
  "count": 2,
  "reference_images": ["data:image/png;base64,..."]
}
```

> **Dreamina (`model: "dreamina"`)** - CapCut's Dreamina, run on the **Dreamina accounts** in
> Settings → Dreamina accounts (PLUS/MAX plan). Same endpoint, own fields and rules; every option is
> checked against the model's own lists on Dreamina (a value it does not offer → `400`, never swapped).
> - `dreamina_model` (optional): a Dreamina model key (e.g. `high_aes_general_v50`) or its display name
>   (e.g. `Seedream 5.0 Lite`). Omitted → the first model that offers the mode. Unknown / not for the
>   mode → `400 INVALID_MODEL` (the error lists the usable keys).
> - `mode`: `text_to_image` or `image_to_image` (aliases `t2i` / `i2i` / `reference`). Omitted →
>   `image_to_image` when reference images are sent (or the prompt `@`-names a library character),
>   else `text_to_image`. `text_to_image` ignores images sent along.
> - `reference_images`: up to the model's cap (GPT Image 16, Nano Banana 14, Seedream 5.0 Pro / Flash 10,
>   Seedream 5.0 Lite 6 ...).
>   `@tag` works: `@luna` in the prompt points to the image with `"name": "luna"` (§6.1). With
>   `{"path": ...}` the `@` name is the file's own name and `name` is ignored; `name` only applies to
>   base64 / `data` entries. Over the cap → `400 TOO_MANY_REFERENCES`.
> - `aspect_ratio` (default `1:1`), `resolution` (e.g. `1k` / `2k` / `4k`, default `2k`), `count`
>   (images, from the model's list, default `1`), `quality` (GPT Image models only: `low` / `medium` /
>   `high` ...). Invalid → `400 INVALID_ASPECT_RATIO` / `INVALID_RESOLUTION` / `INVALID_COUNT` /
>   `INVALID_QUALITY`.
> - Alternative field names are accepted too: `model_key` = `dreamina_model`, `num_images` = `count`.
> - `remove_logo` (optional): `false` = keep the file exactly as Dreamina returns it, including the "AI" badge on
>   images from free accounts; `true` or omitted = the app strips that badge as before. Not a boolean →
>   `400 INVALID_FIELD`.
> - **Upscale a Dreamina image / video made earlier** (since 6.3.0): a completed Dreamina create task also returns
>   `meta.item_ids` (one id per result; `""` when unknown). Send `{"model": "dreamina", "mode": "upscale",
>   "item_id": "<id>"}` with the target: image (`/api/image/generate`) `resolution` = `2k` / `4k` / `8k`; video
>   (`/api/video/generate`) exactly ONE of `resolution` = `2k` / `4k` or `fps` = `30` / `60`. No `prompt` needed.
>   It runs on the account that made the item; ids are valid for the running app session only. Errors: unknown id /
>   wrong kind / missing or extra target → `400 INVALID_FIELD`; wrong size → `400 INVALID_RESOLUTION`; that account
>   is off → `503 NO_DREAMINA_ACCOUNT`; Dreamina refused → `502 DREAMINA_FAILED`.
> - **Accounts:** enabled Dreamina accounts (Image column on) with credit left; per-account job cap
>   from the server; round-robin; expired cookie / no credit before any file was made → the next
>   account; every account busy → the task waits for a slot up to 15 minutes (`503 NO_FREE_SLOT`).
> - **Result:** `results` = the images; `meta`: `mode` (`img_t2i` / `img_ref`), `model`,
>   `aspect_ratio`, `resolution`, `count`, `account`, `partial`.

Dreamina example - reference image with `@tag`:

```json
{
  "prompt": "@luna reading in a cozy cafe",
  "model": "dreamina",
  "aspect_ratio": "16:9",
  "resolution": "2k",
  "reference_images": [{"data": "data:image/png;base64,...", "name": "luna"}]
}
```

### 5.2 Video — `POST /api/video/generate`

| Field | Type | Required | Default | Notes |
|-------|------|:--------:|---------|-------|
| `prompt` | string | ✅ | — | Motion / scene description. Optional only for an `omni_vids` `upscale` request. |
| `model` | string | ✅ | — | One of `veo_31_lite`, `veo_31_lite_relaxed`, `omni_flash_12`, `omni_vids`, `gemini`, `meta_muse`, `dreamina`. Missing → `400 MISSING_MODEL`; an unknown Veo name → the server's default model (`veo_31_lite`). **A model Google retired** (from 2026-12-09: `veo_31_fast`, `veo_31_quality` → use `veo_31_lite`; `omni_flash` → use `omni_flash_12`) returns `400 MODEL_RETIRED` naming the replacement id. **`omni_vids`** = Google Vids (see the Google Vids note below). **`meta_muse`** = Meta Muse (see the Meta Muse note below). **`dreamina`** = Dreamina, also takes `reference_videos` / `reference_audios` on mode `omni` (see the Dreamina note below). `veo_31_lite_relaxed` requires **ULTRA** accounts. **`omni_flash_12`**: see the `mode` note. Live list with each model's limits: `GET /v1/models` (§5.7). |
| `aspect_ratio` | string | ❌ | `16:9` | `16:9` or `9:16` (`landscape` / `portrait` and `9x16` are also accepted). Unrecognised → `16:9`. |
| `mode` | string | ❌ | `text_to_video` | `text_to_video` (0 refs) · `start_image` (1 ref) · `start_end_image` (2 refs: start + end frame) · `components` (Veo up to 3 refs, Omni Flash 1.2 up to 10; supports `voice` and `reference_video`). **Every mode works on both Veo and Omni Flash** (Omni Flash `start_end_image` needs the server config's `i2v_end` mapping — without it the request is rejected with a clear reason). |
| `reference_images` | array | ❌ | `[]` | Up to **3** base64 images (Veo); **Omni Flash 1.2 `components` up to 10** (up to **5** when a `reference_video` is present). **Required when `mode != text_to_video`** — except `components`, which may use `reference_video` instead, or only `@Name` of a library character when characters are in use (§6.3). Each image may include a `name` to bind it via `@name` in the prompt — Veo (§6.1). |
| `reference_video` | string/object | ❌ | — | **Omni Flash + `components` mode only** — the **edit-video** flow: the clip (≤ **15s**) is restyled per the prompt, optionally with up to 5 ingredient images. Accepts a base64/data-URI string (`data:video/mp4;base64,...`) or `{"path": "...", "name": "..."}` (file on the app machine). Always renders **720p** (cannot be combined with `"360p"`). Clips over 15s are rejected — trim before sending. |
| `resolution` | array | ❌ | `["720p"]` | Any of `"360p"`, `"720p"`, `"1080p"`, `"4K"`. **`360p` is Omni Flash only** (server-config gated) — the base video generates at 360p, cheaper on credits; **a 360p source upscales to 720p only**, so valid combos are `["360p"]` or `["360p", "720p"]` (adding `1080p`/`4K` is rejected). `1080p`/`4K` are produced by upscaling a 720p base; **only `4K` requires an ULTRA account**. Invalid values → `720p`. One output file per produced resolution: `results` carries **every** requested resolution in processing order (before 2026-10-07 only the last resolution's file was returned). |
| `voice` | string / array | ❌ | `""` | Lowercase voice id (`"aoede"`) or a list of ids. Used in modes `components` and `extend`. To give a voice to **one specific person**, write it in the prompt: `@mia (voice: @Achernar) says: ...` (§5.13). Most voices per video: `max_voices` in `GET /v1/models` (Omni Flash 1.2: 5, Veo 3.1 Lite: 1); voices over the limit are not sent. |
| `video_length` | int | ❌ | (model default) | Clip length in seconds. Veo: `4`/`6`/`8`; Omni Flash 1.2: `3`–`15` (`11`–`15` need a paid Google AI plan; `start_end_image` over 10s uses the start frame only, like the Flow web). Veo `components` mode runs `8` only (other values → 8s). Unsupported values → default (8s). **Veo `4`/`6` require an ULTRA account** (Omni Flash doesn't); with no ULTRA account (Veo `4`/`6`) or no paid account (Omni Flash 1.2 `11`–`15`) the default 8s is used. The edit flow (`reference_video`) ignores this — length follows the source clip. |
| `count` | int | ❌ | `1` | **Veo / Omni Flash** (since 6.3.0): videos per prompt, an integer **1-4**; one job, one account, every file is returned in `results`. Out of range → `400 INVALID_COUNT`. `meta_muse` and `dreamina` have their own `count` (see each provider's note below). |
| `clip_id` | string | ❌ | — | **Veo / Omni Flash** (since 6.3.0): upscale the clip of a completed task. A completed Flow video task returns `meta.clip_id` and `meta.upscale_available`; send `{"model": "<Flow model>", "mode": "upscale", "clip_id": "<meta.clip_id>", "resolution": "1080p"}` (`1080p` or `4K`; `720p` for a 360p clip). No `prompt` needed. It runs on the account that made the clip, within the running app session. Errors: `400 UNKNOWN_CLIP`, `400 INVALID_RESOLUTION`, `400 ALREADY_UPSCALED`, `409 CLIP_ACCOUNT_UNAVAILABLE` (that account is off), `503 RUNTIME_CONFIG`. |
| `remove_logo` | bool | ❌ | (Flow Video page switch) | Remove the logo from videos made on **Pro/Free** accounts: the "Veo" text (Veo) or the ✦ mark (Omni Flash), at 720p and 1080p (360p / 4K are left as is). `true` removes, `false` keeps; omitted → follows the Flow Video page's "Show Veo / Gemini logo" switch (off = remove) **and** the master "Auto-remove logo on download" switch (Remove video logo tab; off = keep). An explicit `true` removes even when the master switch is off. **ULTRA** accounts: when omitted, Google turns the logo off at the source per that switch (no extra processing); with `true` the app still checks and removes the logo if the video has one. Wrong type → `400 INVALID_FIELD`. Logo removal runs one video at a time (adds ~1–4 s per video). |
| `use_characters` | bool | ❌ | (app switch) | Use / ignore the **character library** for this task only (Veo, Omni Flash, `omni_vids`, `gemini`, `meta_muse`, `dreamina`) - see §5.1 and §6.3. Dreamina follows the app switch when the field is omitted (no explicit `true` needed, unlike `meta_muse`); `false` turns it off for the task. Not a boolean → `400 INVALID_FIELD`. |
| `auto_fix_prompt` | bool | ❌ | `true` | When the server blocks the request because of the **prompt** (celebrity, sensitive content, minor, copyright...), the app asks an LLM to rewrite it and runs again, at most 2 times, while the task stays `running` (Flow models; **from version 6.0.8** also Google Vids `omni_vids`, Google Pics `nano_pics`, Meta Muse `meta_muse`, Dreamina `dreamina` and OpenAI `POST /api/openai/generate` - these services only report a generic refusal, not whether the prompt or an image caused it, so the app still tries a prompt rewrite and, if an image was the cause, the task ends `failed` as before after 2 tries; needs PLUS+ and Settings → LLM assistant turned on). Blocked **reference / input images** are never rewritten. `false` → fail right away with the original 400 (for clients that rewrite prompts themselves). A rewritten task adds `prompt_rewrites`, `original_prompt`, `final_prompt` to `/api/status` and `/api/result` (`prompt` stays what you sent). Not a boolean → `400 INVALID_FIELD`. |

```json
{
  "prompt": "water flowing over rocks, cinematic",
  "model": "veo_31_lite",
  "aspect_ratio": "16:9",
  "mode": "start_image",
  "reference_images": ["data:image/png;base64,iVBORw0KGgo..."],
  "resolution": ["720p", "1080p"],
  "video_length": 8
}
```

> **Reference order:** for `start_end_image`, `reference_images[0]` is the start
> frame and `reference_images[1]` is the end frame. For `start_image`, only
> `reference_images[0]` is used.
>
> **Mode is not strictly validated** (Veo / Omni Flash): an unrecognized `mode` without
> `reference_images` behaves like `text_to_video`. Values are case-sensitive: `"Components"` or
> `"START_IMAGE"` is unknown - send them in lowercase. An unrecognized `mode` sent **with**
> `reference_images` is rejected with `400 INVALID_MODE` (it used to run as `text_to_video` and
> silently ignore the images). Only `components` reads the `voice`
> field (Veo up to 3 reference images, Omni Flash 1.2 up to 10). **`omni_vids` is the exception:**
> it validates `mode`, `resolution`, `video_length` and `aspect_ratio` strictly and answers
> `400` with a named reason (see the Google Vids note).
>
> **How values are read (all providers, from 6.2.8).**
> - Clip length: besides `video_length`, the names `duration` and `seconds` are accepted (when several are sent,
>   `video_length` wins). Every provider also takes the text forms `"6"`, `"6s"`, `"6.0"`. A value that cannot be read or is
>   out of range: Flow Video and Grok use the default length (with a ⚠️ line in the log); `omni_vids`, `meta_muse`
>   and `dreamina` answer `400 INVALID_VIDEO_LENGTH`.
> - Flow Video `aspect_ratio`: also accepts `portrait` / `vertical` (= `9:16`), `landscape` / `horizontal`
>   (= `16:9`), `9x16`, `9/16`, and ignores stray spaces. An unrecognised value still produces a `16:9` video.
> - On/off fields are read leniently (Grok `first_frame`, OpenAI `web_search`, upscale `tta`): the strings
>   `"false"`, `"0"`, `"no"`, `"off"` mean **off** (previously any non-empty string meant on).
> - `reference_images` may be a **single** bare item (string or object) instead of a list.
> - A reference image that **cannot be decoded** (not valid base64, or not an image) fails the task with the reason
>   `reference image could not be decoded`. Previously the image was dropped and the task ran without it.
> - A reference image / video sent as `{"path": ...}` whose file no longer exists when the task runs fails the
>   task with `400 REFERENCE_NOT_FOUND`.
> - Whenever a sent value is replaced by a default under the "invalid → default" rules in this document, the
>   app log (Log tab) shows one ⚠️ line with the value sent and the value used.
>
> **Both Veo and Omni Flash are available.** Omni Flash (`model: "omni_flash_12"`; the older `"omni_flash"` was retired on 2026-12-09 and has been removed from the server)
> supports all of `text_to_video`, `start_image`, `start_end_image`, `components` —
> and exclusively adds: `video_length` **3–15s**, **360p** output, and the
> **edit-video** flow (`reference_video` in `components` mode). It needs no ULTRA account.
>
> `resolution` may list multiple values; each is produced if the account tier allows it.

Omni Flash 1.2 example — start + end frame, cheap 360p draft:

```json
{
  "prompt": "animate",
  "model": "omni_flash_12",
  "mode": "start_end_image",
  "reference_images": ["data:image/png;base64,...", "data:image/png;base64,..."],
  "resolution": ["360p"]
}
```

Omni Flash 1.2 example — edit video (restyle a ≤15s clip per the prompt):

```json
{
  "prompt": "make it snow heavily",
  "model": "omni_flash_12",
  "mode": "components",
  "reference_video": "data:video/mp4;base64,...",
  "reference_images": ["data:image/png;base64,..."]
}
```

> **Google Vids (`model: "omni_vids"`)** runs on the Google accounts added in Settings → Google Accounts
> (PLUS/MAX). Same request shape as Veo, with these rules:
> - `mode` (case-insensitive): `text_to_video` (no refs, the default), `start_image` (1 ref =
>   the first frame; extra refs are ignored), `components` (1–3 refs used as ingredients),
>   `video_to_video` (see below) or `upscale` (see below). Aliases `t2v` / `i2v` / `r2v` / `v2v` are accepted. Anything else — including
>   `start_end_image` → `400 INVALID_MODE`.
> - `resolution`: **one** of the server list (today `720p` / `1080p`), as a string or a one-item
>   list — generated directly, no upscale step. Omitted → the first value of the server list.
>   Two values, `360p`, `4K` or any other value → `400 INVALID_RESOLUTION`.
> - `video_length`: an integer **3–15** s (default 5); 1 s of video costs 1 s of the account's
>   quota. Out of range → `400 INVALID_VIDEO_LENGTH`.
> - `orientation` (`landscape` / `portrait`) or `aspect_ratio` (`16:9` / `9:16`); when both are
>   sent, `orientation` wins. Default `16:9`. Anything else → `400 INVALID_ASPECT_RATIO`.
> - `reference_video` is taken only with mode `video_to_video`; any other mode → `400 INVALID_FIELD`. `voice` and `category` are ignored.
> - **Video to video** (`"mode": "video_to_video"`): changes an existing video with the prompt (new style, add a
>   character, change the scene) while keeping its motion. **Runs on Google Vids paid-plan seconds only** - free
>   accounts don't have this mode and are skipped; no paid account with enough seconds → `503 NO_VIDS_PAID_ACCOUNT`.
>   - `reference_video` (required): 1 video `mp4` / `m4v` / `mov` / `webm`, base64 / data URI or
>     `{"path": "..."}` on the app's machine; up to **10 seconds** (server limit) - longer → `400 VIDEO_TOO_LONG`,
>     missing → `400 MISSING_REFERENCE`, other extension → `400 INVALID_VIDEO_FORMAT`, unreadable → `400 BAD_VIDEO`.
>   - The clip is **as long as the source video**, in the source's orientation, and costs exactly that many
>     seconds (`video_length` / `aspect_ratio` are not used). `resolution` works like the other modes.
>   - `reference_images` (optional): up to 3 component images called by `@name` like `components` (library characters too).
> - In `components` mode give each image a `"name"` and write `@name` in the prompt to place that
>   image at that spot (`"@luna meets @grandpa"`); images without an `@` are still sent, in front.
>   **Characters of the library** (Settings → Characters) can be named the same way — `@Anna`
>   adds the character's picture as an ingredient (picture only; the voice is not used by
>   Google Vids). Rules: characters must be in use (the Characters switch, or `use_characters: true`
>   for this task; `false` turns them off for it); the tag must be the character's
>   **full name** (case-insensitive); a character is added only while fewer than 3 images are
>   in the request; an image **you sent** with that same `name` wins over the character. Up to 3
>   ingredients in total; with none at all → `400 MISSING_REFERENCE`.
> - **Accounts:** an account is used when it is **ON** in Settings → Google Accounts (and its Video box
>   is on) and has at least `video_length` seconds left; each takes at most the server's
>   per-account number of jobs at once, and seconds are reserved while a job runs. Rotation is
>   round-robin with failover to the next account on an auth / quota / rate-limit / upstream
>   failure; a dead cookie is renewed from the account's profile first. An account whose cookie
>   cannot be renewed is **switched OFF** in the app; one whose seconds ran out only gets its
>   **Video** box unticked (with *Auto-disable accounts that hit their limit* on) — Google Pics
>   keeps using it (same as the Vids page). When every usable account is busy the task stays `pending` and **waits** for a
>   free slot (up to 15 min) instead of failing.
> - **Result:** a completed task also carries `meta` in `GET /api/status/{task_id}` and
>   `GET /api/result/{task_id}`:
>   `mode` (`t2v` / `i2v` / `r2v` / `v2v` / `upscale`), `resolution` (`720p` / `1080p`), `orientation`
>   (`landscape` / `portrait`), `duration` (seconds), `account` (the Google Vids account email
>   that made the clip), `clip_temp_id` (the id an upscale request needs) and
>   `upscale_available` (`true` when the clip can still be upscaled — it is not 1080p yet) and
>   `logo_removed` (`true` when the Gemini ✦ logo was removed from the returned file).
> - `remove_logo` (optional, on generation and `upscale` requests): `true` removes the Gemini ✦
>   logo from the video (720p / 1080p; 1080p is an upscaled version and may keep a very faint
>   trace on busy textures); `false` keeps the video exactly as Google made it. **Omitted** (or
>   `null`) → follows the **"Show Gemini logo"** switch of the Google Vids page (default: switch
>   off = remove) **and** the master **"Auto-remove logo on download"** switch in Video Tools → Remove video
>   logo (master off = keep). Not a boolean → `400 INVALID_FIELD`. A video without the logo, or a failed
>   removal, is returned as is (`logo_removed: false`).
> - **Upscale:** `{"model": "omni_vids", "mode": "upscale", "clip_temp_id": "<meta.clip_temp_id>"}`
>   (no `prompt` needed) makes the 1080p version of a clip made by a **completed `omni_vids`
>   webhook task of the same app session** — clips made on the Vids page are not reachable. It
>   runs only on the account that made the clip, keeps its length and orientation, and never
>   fails over to another account (if that account is busy the task waits for it). The result
>   is a new task with its own file. Unknown id → `400 UNKNOWN_CLIP`, already 1080p →
>   `400 ALREADY_UPSCALED`, that account off or failed → `409 CLIP_ACCOUNT_UNAVAILABLE`, clip
>   expired on Google's side → `400 CLIP_GONE`.

Google Vids example — components with @names:

```json
{
  "prompt": "@luna walks down the road and meets @grandpa",
  "model": "omni_vids",
  "mode": "components",
  "aspect_ratio": "16:9",
  "resolution": ["1080p"],
  "video_length": 6,
  "reference_images": [
    {"data": "data:image/png;base64,...", "name": "luna"},
    {"data": "data:image/png;base64,...", "name": "grandpa"}
  ]
}
```

Google Vids example - video to video (paid-plan account, source video up to 10 s):

```json
{
  "prompt": "@luna walks next to the dog, watercolor style",
  "model": "omni_vids",
  "mode": "video_to_video",
  "resolution": ["720p"],
  "reference_video": {"path": "D:/clips/dog.mp4"},
  "reference_images": [{"data": "data:image/png;base64,...", "name": "luna"}]
}
```

Google Vids example — upscale the clip of a completed task:

```json
{
  "model": "omni_vids",
  "mode": "upscale",
  "clip_temp_id": "ABCD...WXYZ"
}
```

> **Gemini (`model: "gemini"`, versions newer than 6.3.4)** - same accounts, limits and way of running as Gemini in §5.1.
>
> - `mode`: `text_to_video` | `image_to_video`. `aspect_ratio`: `16:9` (default) | `9:16`. 720p with sound.
> - `video_length`: `10` (default) | `15` seconds. **15 seconds needs an Ultra account**; anything else → `400 INVALID_VIDEO_LENGTH`.
> - `image_to_video` takes `reference_images` and `reference_videos` (`.mp4`, `.mov`, `.webm`), at most **10** files together, @tags work. No
>   `reference_audios` (`400 INVALID_FIELD`).
> - The first time a reference file is uploaded or sent, Google shows its content-use terms: the app accepts them for the account owner
>   and writes a line to the log. `403 GEMINI_SETUP_REQUIRED` is left only for an account that has not passed Gemini's opening screen:
>   open gemini.google.com with that account once.
> - `count`: videos per task, `1`-`4` (default `1`), same rules as `count` for Gemini images.
> - A video takes about 3-8 minutes. `meta`: `mode`, `aspect_ratio`, `duration`, `logo_removed`, `account`, `requested`, `returned`.

> **Meta Muse (`model: "meta_muse"`)** runs on the Muse accounts added in Settings → Muse accounts
> (Meta account login; PLUS/MAX) - the same `meta_muse` model as on `/api/image/generate`. Muse is
> an AI agent: the prompt is sent as written, and the options below become words in the request.
> - `mode` (case-insensitive): `text_to_video` or `image_to_video` (aliases `t2v` / `i2v`;
>   `start_image` is accepted as `image_to_video`). Omitted → `image_to_video` when
>   `reference_images` / `reference_videos` are sent, else `text_to_video`. Anything else →
>   `400 INVALID_MODE`; `image_to_video` with neither an image nor a video → `400 MISSING_REFERENCE`;
>   `text_to_video` ignores any image / video sent. This is the **Components → Video** tab of the Meta
>   Muse page.
> - `reference_images` (`image_to_video`): **exactly 1** image and no video = the first frame; **2 or
>   more** components (or any video) = references (characters / objects / setting). Positional, no `@tag`.
> - `reference_videos` (`image_to_video`, since 6.0.4): a list of **video
>   components**, each entry shaped like a `reference_images` entry (`{"path": ...}` or
>   `{"data": "data:video/mp4;base64,...", "name": ...}` or a bare base64 string). `reference_video`
>   (one video) is accepted too. Formats follow the server list (today `.mp4`), up to **11.5 MB** per
>   video and about **11.5 MB** of video per request (measured 29 Nov 2026: 11.3 MB goes through, larger
>   ones make the Muse server drop the connection). By default a video is a **reference** (characters /
>   setting / action): Muse generates a new video based on it and does not keep the source video - describe
>   the new scene in the prompt. To edit or continue that very video use `video_mode` below. Videos are
>   sent before images.
>   Errors: wrong format → `400 INVALID_REFERENCE`; too large → `400 REFERENCE_TOO_LARGE`; sent to
>   `/api/image/generate` or not enabled by the server → `400 INVALID_FIELD`.
> - `reference_audios` (optional, since 6.3.0): a list of **audio references** (`.mp3`, `.wav`, `.m4a` per the server
>   list), each entry shaped like a `reference_videos` entry. Name them in the prompt as `@Audio1`, `@Audio2`... in
>   the order sent. Today Muse's video tool does not take audio as an input, so Muse **puts that exact file on the
>   video as its soundtrack** after generating it (measured 27 Dec 2026): the voice is your recording, lip movement
>   only follows the line written in the prompt. Audio alone (no image / video) still runs. Errors: wrong format →
>   `400 INVALID_REFERENCE`; too large → `400 REFERENCE_TOO_LARGE`; sent to `/api/image/generate` or not enabled by
>   the server → `400 INVALID_FIELD`.
> - `video_mode` (optional, since 6.3.0): what the attached video is for. `reference`
>   (default) = a reference; `edit` = **edit the video**: keeps the scene, motion and length of the source
>   and changes it per the prompt (e.g. "make the coat red and add falling snow"); `extend` = **continue
>   the video** from its last frame - the result holds only the new part (write its length in the prompt
>   or `video_length`). `edit` / `extend` need `reference_videos` (the first video is the source; images
>   are extra references), missing → `400 MISSING_REFERENCE`. Any other value, sending it to
>   `/api/image/generate`, or a mode the server has not enabled → `400 INVALID_FIELD`. Over MCP: put it
>   in `options` (`{"video_mode": "edit"}`). In the app: the **Edit video** / **Continue video** buttons in the
>   Progress column of a finished video row (Meta Muse page), and the **Use the attached video to** box of the
>   Muse node in Workflow.
> - Images + videos together are capped by the server (today **14**); over the cap →
>   `400 TOO_MANY_REFERENCES`.
> - `aspect_ratio`: one of the server list - today `16:9, 9:16, 1:1, 4:3, 3:4, 21:9`. Default
>   `16:9`. Anything else → `400 INVALID_ASPECT_RATIO`.
> - `count`: videos per prompt, `1` or `2` (default `1`). Anything else → `400 INVALID_COUNT`.
> - `video_length` (optional): an integer number of seconds, **1–60**; it is added to the request
>   as `"N second video."`. The length can also simply be written in the prompt
>   (`"an 8 second video ..."`). Not an integer or out of range → `400 INVALID_VIDEO_LENGTH`.
> - Not supported for `meta_muse`: `resolution`, `voice`, `remove_logo`, `upscale` (ignored).
> - **Accounts / quota:** same as the image side (§5.1 Meta Muse note): enabled Muse accounts with
>   quota left, round-robin, the server's per-account job cap (today 5), failover to the next
>   untried account, waits up to 15 min for a free slot.
> - **Result:** `results` = `count` videos (MP4 with sound). A completed task also carries `meta`:
>   `mode` (`t2v` / `i2v`), `aspect_ratio`, `count` (files delivered), `account` and
>   `partial: true` when some videos were saved before the run stopped / failed.

Meta Muse example - image to video (first frame, 8 s, 9:16):

```json
{
  "prompt": "slow push in, steam rising",
  "model": "meta_muse",
  "mode": "image_to_video",
  "aspect_ratio": "9:16",
  "video_length": 8,
  "reference_images": ["data:image/png;base64,..."]
}
```

Meta Muse example - components to video (1 video + 1 image as references, 6 s):

```json
{
  "prompt": "the old man from the image slices peppers in the kitchen from the video, the dog sits next to him",
  "model": "meta_muse",
  "aspect_ratio": "16:9",
  "video_length": 6,
  "reference_videos": [{"path": "D:/clips/kitchen.mp4"}],
  "reference_images": [{"path": "D:/refs/old_man.jpg"}]
}
```

> **Dreamina (`model: "dreamina"`)** runs on the Dreamina accounts (Video column on; PLUS/MAX plan) -
> the same `dreamina` model as on `/api/image/generate`, same `dreamina_model` field.
> - `mode`: `text_to_video` (alias `t2v`), `image_to_video` (aliases `i2v` / `frames` / `start_image` / `first_last_frames`:
>   1 image = first frame, 2 images = first + last frame when the model has a last frame), `omni`
>   (aliases `omni_reference` / `reference`: image + video + audio references, named with `@tag`).
>   Omitted → `omni` when videos / audios or 3+ images are sent, `image_to_video` for 1-2 images,
>   else `text_to_video`.
> - `reference_videos` / `reference_audios` (**`omni` only**): lists with the same entries as
>   `reference_images` - a base64 / data-URI string, `{"data": "...", "name": "beat"}`, or
>   `{"path": "D:/..."}` (a file on the machine running the app). Video: mp4 / mov / webm / m4v;
>   audio: mp3 / wav / m4a / aac / ogg. `"name"` is the `@` name in the prompt (`@beat`); without it
>   the file name is used. With `{"path": ...}` (images too) the `@` name is always the file's own
>   name and `name` is ignored - `name` only applies to base64 / `data` entries.
>   Sent on another mode → `400 INVALID_FIELD`; bad base64 / wrong file type → `400`.
> - Omni reference caps per model, **per kind and in total** (e.g. Seedance 2.5: 30 images, 10 videos,
>   10 audios, 50 in total; Seedance 2.0: 9 / 3 / 3, 12 in total, needs at least one image or video).
>   Over a cap → `400 TOO_MANY_REFERENCES`; a required kind missing → `400 MISSING_REFERENCE`.
> - `aspect_ratio` (default `16:9`, or the model's first ratio when it has no `16:9`; `image_to_video`
>   takes `auto` = the image's ratio when the model offers it, and on such a model the default for
>   `image_to_video` is `adaptive`, the same as `auto`), `resolution` (default `720p` when the model offers it, else the
>   model's first resolution), `video_length` (seconds within the model's range,
>   default = the model's default), `count` (videos 1-4, default 1 - each video is one generation,
>   charged apart).
> - Alternative field names are accepted too: `model_key` = `dreamina_model`, `duration` = `video_length`,
>   `num_videos` = `count`.
> - A generation Dreamina accepted then failed → `502 DREAMINA_FAILED`, **not** re-sent (it may have
>   been charged).
> - **Prompt length:** Dreamina takes at most 7000 characters; longer → `400 PROMPT_TOO_LONG` (nothing is sent).
> - **Account plan (since 6.0.5):** free Dreamina accounts only get a few models (currently Seedream 5.0 Flash
>   for images, Seedance 1.0 Fast for video); the app skips accounts whose plan cannot use the task's model. No
>   account with a sufficient plan → `403 DREAMINA_PLAN`. `GET /v1/models` tells per model: `dreamina.free`
>   (usable by free accounts), `dreamina.accounts` (enabled accounts that can use it), `dreamina.unlimited` (the
>   levels currently on an Unlimited offer, e.g. `["720p"]`), `dreamina.unlimited_only` (the Unlimited switch is
>   on); `dreamina.plan_checked: false` means the app has not finished checking, the first three are `null` -
>   call again in a few seconds. `GET /api/accounts` gives each Dreamina account's `plan` (`free` / `standard` /
>   `artisan` / `maestro`).
> - **Unlimited (since 6.0.5):** the Webhook shares the **Prefer Unlimited runs** switch of the Dreamina
>   page, for images and videos alike; there is no request parameter. While it is on, a task only runs on
>   the Unlimited (0-credit) offer Dreamina currently gives the account, which depends on model /
>   resolution / quality / length. An account without the offer is skipped for the next one; when no
>   account has it → `409 DREAMINA_NO_UNLIMITED`, nothing is sent and no credits are used. Each account
>   runs one Unlimited generation at a time, so tasks queue up.
> - **Result:** `results` = the MP4 videos; `meta`: `mode` (`vid_t2v` / `vid_frames` / `vid_omni`),
>   `model`, `aspect_ratio`, `resolution`, `video_length`, `count`, `account`, `partial`.

Dreamina example - Omni with one image, one video and one audio reference:

```json
{
  "prompt": "@luna dances to @beat, camera moves like @move",
  "model": "dreamina",
  "mode": "omni",
  "video_length": 5,
  "reference_images": [{"data": "data:image/png;base64,...", "name": "luna"}],
  "reference_videos": [{"path": "D:/clips/move.mp4"}],
  "reference_audios": [{"path": "D:/audio/beat.mp3"}]
}
```

### 5.3 Grok — `POST /api/grok/generate`

| Field | Type | Required | Default | Notes |
|-------|------|:--------:|---------|-------|
| `prompt` | string | ✅ | — | Prompt. |
| `mode` | string | ❌ | `t2v` | `t2i` (text→image) · `i2i` (image→image) · `t2v` (text→video) · `i2v` (image→video). Invalid mode → task fails. |
| `aspect_ratio` | string | ❌ | `9:16` | Image (`t2i`/`i2i`): `9:16, 16:9, 1:1, 2:3, 3:2, 4:3, 21:9, 5:2`. Video (`t2v`/`i2v`): `9:16, 16:9, 1:1, 2:3, 3:2`. Unknown → `9:16`. |
| `reference_images` | array | ❌ | `[]` | `i2i` up to **5** images; `i2v` up to **14** component images (up to **3** frames with `first_frame: true`). Base64 or `path` (§6); more than that → `400 TOO_MANY_REFERENCES`. **Required for `i2i` and `i2v`** (≥1, else the task fails). Ignored for `t2i` / `t2v`. |
| `video_length` | int | ❌ | `6` | `6`, `10` or `15` (seconds). **Video modes only** (`t2v`/`i2v`). Other values → `6`. |
| `resolution` | string | ❌ | `480p` | `480p`, `720p` or `1080p`. **Video modes only.** Image modes (`t2i`/`i2i`) always output **1K**. |
| `first_frame` | bool | ❌ | `false` | **`i2v` only.** `true` = images are frames: 1 image = opening frame, 2 = opening + closing frame, 3 = opening + middle + closing frame (more than 3 → `400 TOO_MANY_REFERENCES`); `false` = reference ingredients (multiple refs). |
| `count` | int | ❌ | `1` | **Image modes only** (`t2i`/`i2i`), since 6.3.0: images per request, an integer **1-4**; all images are returned in `results`. Out of range → `400 INVALID_COUNT`. Video modes do not read it (one clip per request). |
| `sound` | bool | ❌ | `true` | **Video modes only** (`t2v`/`i2v`), since 6.3.0: `false` = a clip without sound. A value that is not true / false → `400 INVALID_FIELD`. |
| `speed_mode` | bool | ❌ | `false` | **`t2i` only**, since 6.3.0: `true` = the Grok page's "Speed" choice; the default is "Quality". A value that is not true / false → `400 INVALID_FIELD`. |

```json
{
  "prompt": "make it rain over the city",
  "mode": "i2v",
  "aspect_ratio": "16:9",
  "video_length": 6,
  "resolution": "720p",
  "first_frame": false,
  "reference_images": ["data:image/png;base64,iVBORw0KGgo..."]
}
```

> Video modes make **one** clip per request. Image modes (`t2i`/`i2i`) make `count` images, default 1 (since
> 6.3.0; before that always one image). There is no `image_generation_count` parameter.
> - **Accounts** (run mode in Settings → Grok):
>   - **Grok accounts** (default): only enabled accounts are used, with the **Image** box ticked for
>     `t2i`/`i2i` and the **Video** box for `t2v`/`i2v`. Round-robin; each account takes at most the
>     server's per-account job count, the rest wait their turn. When Grok reports a limit the task
>     moves to another account (that account rests 30 minutes, or gets its Image/Video box unticked
>     when "Auto-disable accounts that hit their limit" is on); a logged-out account is marked
>     expired and the task moves on. Every account resting → the task is `failed` (Limit Reached).
>   - **Extension** (fallback): one account - the one logged in on the grok.com tab, driven through
>     the extension. Extension not connected → the task is `failed`.
> - An account Grok does not allow the chosen option (e.g. `1080p`) fails the task at once, with
>   no retry.

### 5.4 Meta AI — `POST /api/meta/generate`

Generates on **Meta AI (vibes.ai)** with a logged-in Meta account. Unlike the
other endpoints, reference images are passed as **named fields** (not a
`reference_images` list) — see §6.2.

| Field | Type | Required | Default | Notes |
|-------|------|:--------:|---------|-------|
| `prompt` | string | ✅ | — | Prompt. |
| `mode` | string | ❌ | `t2i` | `t2i` (text→image) · `t2v` (text→video) · `i2i` (image→image, components) · `i2v` (image→video). Invalid mode → task fails. |
| `aspect_ratio` | string | ❌ | `9:16` | One of `9:16`, `16:9`, `1:1`. Unknown → `9:16`. |
| `resolution` | string | ❌ | `720p` | `480p` or `720p`. **Video modes only** (`t2v`/`i2v`). Images are site-derived: `1:1` → 1280p, else 720p. |
| `count` | int | ❌ | `1` | Outputs per prompt, **1–4** (clamped). Images: `count` in one batch; video: `count` clips. |
| `remove_logo` | bool | ❌ | (Meta AI page switch) | **Images only** (`t2i` / `i2i`): remove the "◯ Meta AI" logo in the bottom-right corner (pixel restore; 810×1440 / 1440×810 / 1280×1280 images). `true` removes, `false` keeps; omitted → follows the Meta AI page's "Show Meta AI logo" switch (off = remove). Images without the logo are left as is. Wrong type → `400 INVALID_FIELD`. |
| `extend_10s` | bool | ❌ | `false` | **Video modes only** (`t2v`/`i2v`), since 6.3.0: `true` = make the clip, then extend it to **10 seconds**, like the Meta AI page's switch; takes longer. Image modes ignore it. A value that is not true / false → `400 INVALID_FIELD`. |
| `character_image` | base64 | i2i¹ | — | Subject/character component (§6.2). Also accepts `subject_image`. |
| `scene_image` | base64 | i2i¹ | — | Scene component. |
| `style_image` | base64 | i2i¹ | — | Style component. |
| `start_image` | base64 | i2v¹ | — | The start frame of `i2v`. Since 6.3.0 not required when component images are sent (see ¹). |
| `end_image` | base64 | ❌ | — | Optional end frame for `i2v` (start→end interpolation). |

¹ **i2i** requires **at least one** of `character_image` / `scene_image` / `style_image`.
**i2v** requires `start_image`, or (since 6.3.0) at least one of `character_image` / `scene_image` / `style_image`
without `start_image` (components to video: the video is made from the prompt, guided by those components; an
`end_image` sent without `start_image` is not used). With neither a start frame nor a component the task fails.
Text modes (`t2i` / `t2v`) ignore any images sent.

```json
{
  "prompt": "a cat astronaut floating in space",
  "mode": "t2i",
  "aspect_ratio": "1:1",
  "count": 1
}
```
```json
{
  "prompt": "same character in a forest at dawn",
  "mode": "i2i",
  "aspect_ratio": "16:9",
  "character_image": "data:image/png;base64,iVBORw0KGgo...",
  "scene_image": "data:image/jpeg;base64,/9j/4AAQ..."
}
```
```json
{
  "prompt": "slow pan across the scene",
  "mode": "i2v",
  "aspect_ratio": "16:9",
  "resolution": "720p",
  "start_image": "data:image/png;base64,iVBORw0KGgo...",
  "end_image": "data:image/png;base64,iVBORw0KGgo..."
}
```

> Meta AI has **no `@tag` name-binding** (that is Flow/Veo only); components are
> bound by the named fields above.

### 5.5 OpenAI (GPT Image) — `POST /api/openai/generate`

Generates with the **server's default OpenAI image model** (today **GPT-6 Luna**; older app
builds: GPT Image 2) using a logged-in ChatGPT/OpenAI account. `GET /api/models` shows the
model in use (`openai/...`).
Always produces **exactly one image** per request (like Grok/Meta return the first
result). Reference images are **positional** (no `@tag`).

| Field | Type | Required | Default | Notes |
|-------|------|:--------:|---------|-------|
| `prompt` | string | ✅ | — | Image description. |
| `aspect_ratio` | string | ❌ | `1:1` | One of `1:1`, `3:2`, `4:3`, `16:9`, `21:9`, `2:3`, `3:4`, `4:5`, `9:16`, `custom`. Unknown → `1:1`. |
| `quality` | string | ❌ | `high` | One of `low`, `medium`, `high`. Unknown → `high`. |
| `prompt_mode` | string | ❌ | `auto` | `auto` (model refines the prompt) or `direct` (use the prompt verbatim). Unknown → `auto`. |
| `reasoning` | string | ❌ | `none` | Reasoning effort: `none`, `low`, `medium`, `high`, `xhigh`, `max`. Unknown → `none`. |
| `web_search` | bool | ❌ | `false` | Allow web-search grounding before generating. |
| `openai_model` | string | ❌ | (default model) | Since 6.3.0: picks the image model by a model key of the server's list (case-insensitive, also accepted as `openai/<key>`). Omitted or empty → the default model as before. Unknown key → `400 INVALID_FIELD` listing the valid keys; not a string → `400 INVALID_FIELD`. |
| `reference_images` | array | ❌ | `[]` | Up to the cap of the model that runs: the server's default model (currently **15** images), or the one picked with `openai_model`, base64 or `path` (see §6); more than that → `400 TOO_MANY_REFERENCES`. Passed **positionally** — GPT Image does **not** support `@tag` name-binding. |

```json
{
  "prompt": "a modern minimalist house, golden hour",
  "aspect_ratio": "16:9",
  "quality": "high",
  "prompt_mode": "auto",
  "reasoning": "none",
  "web_search": false,
  "reference_images": ["data:image/png;base64,iVBORw0KGgo..."]
}
```

> **No `model` field needed** — the endpoint runs the server's default model. A
> `model` value, if sent, is ignored. To run another model send `openai_model` (since 6.3.0).
> **Native resolution is capped ~1.57 MP** by the OpenAI backend (aspect ratio is
> honored, absolute 2K/4K pixel sizes are not). There is no `upscale` option on this
> endpoint. See §9.

### 5.6 Image Upscale — `POST /api/upscale/generate`

Upscales one image with the **local Real-ESRGAN engine** — the same engine behind the
**Image Upscaler** tab. No account, no credits, no quota: it runs on your own GPU.

Unlike every other endpoint, this one has **no `prompt`** — the image is the whole
request.

| Field | Type | Required | Default | Notes |
|-------|------|:--------:|---------|-------|
| `image_path` | string | ⚠️ | — | Absolute path to the source image **on the machine running G-Labs**. Use this *or* `image`. |
| `image` | string | ⚠️ | — | Source image as base64 (see §6). Use when the client runs on another machine. |
| `filename` | string | ❌ | — | Only with `image`: seeds the output file name — see the naming rules below. Without it the output is called `wh_ups_<random>_upscaled_x4.png`. |
| `model` | string | ❌ | Upscaler tab's model | Must be an installed model, e.g. `upscayl-standard-4x`, `remacri-4x`, `digital-art-4x`. Unknown → `400 UNKNOWN_MODEL` listing what *is* installed. |
| `scale` | int | ❌ | `4` | Final scale, `2`–`8`. Models are natively 4x; other values are resized from the 4x result. Out of range → `4`. |
| `format` | string | ❌ | `auto` | `auto` (same as source), `png`, `jpg`, `webp`. |
| `suffix` | string | ❌ | `_upscaled` | Appended to the output filename before `_x<scale>`. Empty string → falls back to `_upscaled`. |
| `tile` | int | ❌ | `0` | Engine tile size; `0` = auto. Lower it if the GPU runs out of VRAM. |
| `tta` | bool | ❌ | `false` | TTA mode — slightly better, **much** slower. |

Exactly one of `image_path` / `image` is required; `image_path` wins if both are sent.

```json
{ "image_path": "E:/photos/cat.png", "scale": 4, "model": "upscayl-standard-4x" }
```

```json
{
  "image": "data:image/png;base64,iVBORw0KGgo...",
  "filename": "cat.png",
  "scale": 2,
  "format": "png"
}
```

**One image per request.** Send several requests for a batch — each gets its own
`task_id`.

> ⚠️ **Requests run one at a time.** The engine is a GPU process; running several at
> once would fight over VRAM. Extra requests sit in a FIFO queue and report
> `pending`, then `running` when their turn comes. This is the one endpoint that
> does **not** parallelise — the others scale across *accounts*, this one is bound
> to a single GPU.

> 💡 **Prefer `image_path` when the caller is on the same machine** (n8n, a local
> script). Base64 inflates the payload by ~4/3 and the body cap is 50 MB, so a
> large 4K PNG can exceed it. `image_path` has no size limit and skips the encode
> entirely.

#### Where the file lands, and what it is called

**Folder**, in this order:

1. The **Output folder** set on the app's **Image Upscaler** tab, if it is not empty.
2. Otherwise `<G-Labs output folder>/upscale_output` — next to `image_output`,
   `veo_output`, etc.

Never beside the source image (which is what the Upscaler *tab* does): a webhook
source is often a temp file, so the result would land in the OS temp folder and get
swept away. The **Save mode / per-task subfolder** option on the Upscaler tab is also
**not** applied — webhook results always go straight into the folder above.

**File name:**

```
<base><suffix>_x<scale>.<ext>
```

| Part | Where it comes from |
|------|---------------------|
| `<base>` | With `image_path`: the source file's name without extension. With `image`: the `filename` you sent, plus a short random string (the payload is written to a temp file first). Neither given → `wh_ups_<random>`. |
| `<suffix>` | The `suffix` field — default `_upscaled`. An **empty string falls back to `_upscaled`**, same as leaving the field blank on the Upscaler tab; there is no way to produce a name with no suffix. |
| `<scale>` | The `scale` field — default `4`. |
| `<ext>` | The `format` field. `auto` (default) copies the source extension, falling back to `png` for anything that is not png/jpg/webp; `jpeg` is normalised to `jpg`. |

Examples:

```
image_path=E:/photos/cat.png, scale=4              → cat_upscaled_x4.png
image_path=E:/photos/cat.heic, scale=2, format=webp → cat_upscaled_x2.webp
image + filename="cat.png", scale=4                → cat_a1b2c3d4_upscaled_x4.png
```

**Name collisions never overwrite.** If the target name already exists, `_2`, `_3`, …
is appended before the extension — so upscaling the same source twice gives you
`cat_upscaled_x4.png` and `cat_upscaled_x4_2.png`, not one file silently replaced.

The API only returns `/api/files/...` URLs; it does **not** expose the local path. The
file name inside the URL is the one built above, so you can recognise it — but download
via the URL rather than guessing the path on disk.

**Error codes specific to this endpoint:**

| `error_code` | `error` | Meaning |
|---|---|---|
| 503 | `ENGINE_MISSING` | Real-ESRGAN binary not installed in `bin/`. |
| 503 | `NO_VULKAN_DEVICE` | No Vulkan-capable GPU found. |
| 507 | `GPU_OUT_OF_MEMORY` | The GPU ran out of VRAM. Lower `tile` (e.g. `256`) or use a smaller source image. Distinct from `NO_VULKAN_DEVICE`: the GPU is fine, the image just didn't fit. |
| 400 | `UNKNOWN_MODEL` | `model` is not installed; the message lists the installed ones. |
| 400 | `UNREADABLE_IMAGE` | Source file is corrupt or an unsupported format. |
| 500 | `RESIZE_FAILED` | Engine succeeded but resizing to the requested `scale` failed. |
| 500 | `OUTPUT_DIR_UNWRITABLE` | Output folder cannot be created (drive unplugged?). |
| 500 | `WRITE_FAILED` | The upscale finished but the result could not be copied into the output folder (disk full, file locked, no write permission). |
| 499 | `CANCELLED` | The upscale was stopped before it finished (e.g. stopped from the app or the app was closing). |

`name` is accepted as an alias of `filename`.

### 5.7 Model reference

The **list of models and their limits is not fixed in this document**: Google, Dreamina and the other
providers add, rename and retire models, and G-Labs follows from its server config. Read the live list from
**`GET /v1/models`** (= `/api/models`, OpenAI format, §7) - the Webhook tab's model table shows exactly the
same data. Each entry says which `endpoint` to call and which fields (`params`) to put in the body.

| Catalogue `id` | Provider | `endpoint` · `params` | Notes |
|------|---------|--------|--------|
| `flow/<model>` (e.g. `flow/nano_banana_2`, `flow/veo_31_lite`, `flow/omni_flash_12`) | Google Flow - Nano Banana images, Veo / Omni Flash video | `/api/image/generate` or `/api/video/generate` · `model` | `@tag` references (§6.1); upscale 2K/4K (4K needs ULTRA); Veo `components` 8 s only |
| `pics/nano_pics` | Google Pics | `/api/image/generate` · `model: nano_pics` | positional references; Google accounts in Settings |
| `vids/omni_vids` | Google Vids Omni | `/api/video/generate` · `model: omni_vids` | 720p / 1080p generated directly; Google accounts in Settings |
| `gemini/image`, `gemini/video` | Gemini | `/api/image/generate`, `/api/video/generate` · `model: gemini` | @tag references; Google AI Pro / Plus / Ultra accounts in Settings |
| `muse/image`, `muse/video` | Meta Muse | `/api/image/generate`, `/api/video/generate` · `model: meta_muse` | positional references; Muse accounts in Settings |
| `grok/image`, `grok/video` | Grok Imagine | `/api/grok/generate` · `mode` | `t2i` / `i2i` / `t2v` / `i2v` (§5.3) |
| `meta/image`, `meta/video` | Meta AI (Vibes) | `/api/meta/generate` · `mode` | named reference fields (§6.2) |
| `openai/<model>` | GPT Image (ChatGPT accounts) | `/api/openai/generate` | runs the server's default GPT Image model, or the one picked with `openai_model`; positional references |
| `dreamina/image/<key>`, `dreamina/video/<key>` | Dreamina (CapCut) | image / video endpoint · `model: dreamina`, `dreamina_model` | the live list of your Dreamina accounts; `@tag`; Omni image + video + audio references |
| `upscale/<model>` | Local Real-ESRGAN | `/api/upscale/generate` · `model` | models installed in `bin/realesrgan/models/`; scale 2-8 |

Models Google retired are listed in the catalogue's `retired` map with their replacement and answer
`400 MODEL_RETIRED`. From **2026-12-09**: `veo_31_fast`, `veo_31_quality` → `veo_31_lite`; `omni_flash` →
`omni_flash_12`.

### 5.8 Character library - `/api/characters`

The same library as Settings → Characters in the app (one record per character, the picture is
copied into the app's own folder, so it survives deleting the file you sent). Every call needs
`X-API-Key` and the MAX plan, like generate. Changes show up in the app at once (the Characters
page reloads and the `@Name` thumbnails of the pages refresh).

**Character object** (returned by list / get / create / update):

```json
{
  "name": "Luna",
  "character_id": "3f2b6a4e-...",
  "voice_preset_id": "kore",
  "has_custom_voice": false,
  "personality_notes": "brave, curious",
  "has_image": true,
  "image_url": "http://127.0.0.1:8765/api/characters/Luna/image?v=1761550000"
}
```

`image_url` needs the `X-API-Key` header too (it is not a public link); `?v=` changes when the
picture changes. `GET /api/characters` → `{"characters": [...], "count": n}`, sorted by name.

**Create - `POST /api/characters` → `201`**

| Field | Type | Required | Notes |
|-------|------|:--------:|-------|
| `name` | string | ✅ | Letters and digits only (Unicode letters are fine, e.g. `Ông2`; no spaces, punctuation or symbols - it is the `@tag`), max 64. Unique, **case-insensitive** (`luna` = `Luna`) → else `409 NAME_TAKEN`. |
| `image` | string / object | ✅ | Like a `reference_images` entry: base64 / data-URI string, `{"data": "...", "name": "..."}` or `{"path": "..."}` (file on the app machine, copied). Must be a real PNG / JPEG / WEBP / GIF / BMP picture → else `400 INVALID_IMAGE`. |
| `voice_preset_id` | string | ❌ | One of the 30 Flow preset voices (`achernar`, `kore`, `puck`, ...; case-insensitive), `""` = no voice. Unknown → `400 INVALID_VOICE`. |
| `personality_notes` | string | ❌ | Free text, max 4000. |

A **custom voice** (`voice_performance` / `voice_dialog`) cannot be made through the webhook - it
needs a preview (and captcha) in the app → `400 CUSTOM_VOICE_UNSUPPORTED`. Unknown fields →
`400 UNKNOWN_FIELD`.

**Update - `PUT` or `PATCH /api/characters/{name}` → `200`** - send only what changes:
`new_name` (rename; the `@tag` changes with it; `name` in the body is accepted as an alias),
`image` (new picture, same forms as above), `voice_preset_id`, `personality_notes`. Nothing to
change → `400 NOTHING_TO_UPDATE`. Changing the preset of a character that has a custom voice →
`409 CUSTOM_VOICE_LOCKED` (change it in the app). A rename or a new picture drops the character's
Flow entities so they are re-created with the new name / picture on the next run.

**Delete - `DELETE /api/characters/{name}` → `200`** `{"deleted": "Luna", "character_id": "..."}`
(the picture copy goes too).

Examples:

```bash
# Add a character from a picture sent as base64 (client on another machine)
curl -X POST http://127.0.0.1:8765/api/characters -H "Content-Type: application/json" -H "X-API-Key: YOUR_API_KEY" \
  -d '{"name": "Luna", "image": {"data": "data:image/png;base64,...", "name": "luna.png"}, "voice_preset_id": "kore", "personality_notes": "brave, curious"}'
# → 201 {"name": "Luna", "character_id": "3f2b...", "voice_preset_id": "kore", "has_image": true, "image_url": "...", ...}

# Read one character, then download its picture (the picture link needs the key too)
curl http://127.0.0.1:8765/api/characters/luna -H "X-API-Key: YOUR_API_KEY"
curl -o luna.png "http://127.0.0.1:8765/api/characters/Luna/image" -H "X-API-Key: YOUR_API_KEY"

# Give her a new picture and notes (send only what changes)
curl -X PATCH http://127.0.0.1:8765/api/characters/Luna -H "Content-Type: application/json" -H "X-API-Key: YOUR_API_KEY" \
  -d '{"image": {"path": "E:/chars/luna_v2.png"}, "personality_notes": "brave, curious, loves the sea"}'
```

Errors: `{"error": "...", "error_code": "..."}` with `400` (`INVALID_NAME`, `INVALID_IMAGE`,
`MISSING_IMAGE`, `INVALID_VOICE`, `INVALID_FIELD`, `UNKNOWN_FIELD`, `CUSTOM_VOICE_UNSUPPORTED`,
`NOTHING_TO_UPDATE`), `404 NOT_FOUND`, `409` (`NAME_TAKEN`, `CUSTOM_VOICE_LOCKED`). Creates are safe
to run in parallel: two requests for the same name never both succeed.

### 5.9 Pre-upload - `/api/characters/preupload` and `/api/preupload`

Uploads pictures to your accounts **ahead of time** and records them in each platform's
persistent upload cache, so a later generation (possibly over a slow proxy / VPN) only hits the
cache. Platforms: `flow` (the Flow accounts of the Image page; 1 captcha per upload) and `grok`.
Meta AI is not offered: its upload tokens expire within minutes, so a pre-upload would not survive
until generation. Already-cached pictures are skipped. One run at a time (also against a run
started in the app) → `409 BUSY` while one is going.

| Body field | Type | Default | Notes |
|-------|------|---------|-------|
| `names` | array | every character | `/api/characters/preupload` only: character names (case-insensitive). Unknown name → `404`. Characters without a picture on disk are listed in `skipped`. |
| `images` | array | - | `/api/preupload` only, required: `reference_images` entries. The Flow cache is keyed by **file path**, so with `flow` send `{"path": "..."}` - the same path you will later use in `reference_images`. Grok caches by file **content**, so base64 is fine for it; base64 with `flow` in `providers` → `400 BASE64_NOT_CACHEABLE`. Max 200. |
| `providers` | array | `["flow", "grok"]` (characters: `["flow"]`) | `/api/preupload`: any of `flow`, `grok`. `/api/characters/preupload`: `flow` only - the character library is used by the Flow pages, the Grok page never reads it. Unknown / empty → `400 INVALID_PROVIDERS`. |
| `raw_network` | bool | `false` | `true` = upload without the accounts' proxies (faster; every account then shows one IP). |

Answer `202`: `{"task_id", "status": "running", "type": "preupload", "files", "providers",
"raw_network", "poll_url"}` (+ `characters` / `skipped` for the character variant). Poll
`GET /api/status/{task_id}`: while running it carries `progress` `{done, total, info}`; when
`completed`, `meta` = `{files, raw_network, providers: {flow: {uploaded, cached, failed: [{account,
file, error}], accounts, seconds}, ...}}` (+ `characters` / `skipped`). `POST /api/stop/{task_id}`
stops it between files.

Example - upload two references to Flow and Grok now, use them later by the same path:

```bash
curl -X POST http://127.0.0.1:8765/api/preupload -H "Content-Type: application/json" -H "X-API-Key: YOUR_API_KEY" \
  -d '{"images": [{"path": "E:/refs/car.png"}, {"path": "E:/refs/house.png"}], "providers": ["flow", "grok"]}'
# → 202 {"task_id": "p1q2r3s4", "status": "running", "type": "preupload", "files": 2,
#        "providers": ["flow", "grok"], "raw_network": false, "poll_url": "/api/status/p1q2r3s4"}
curl http://127.0.0.1:8765/api/status/p1q2r3s4 -H "X-API-Key: YOUR_API_KEY"   # progress, then meta
# later: the same paths in reference_images hit the cache
curl -X POST http://127.0.0.1:8765/api/image/generate -H "Content-Type: application/json" -H "X-API-Key: YOUR_API_KEY" \
  -d '{"prompt": "the @car in front of the @house", "reference_images": [{"path": "E:/refs/car.png"}, {"path": "E:/refs/house.png"}]}'
```

> Note: a Flow pre-upload is reused by webhook image and Veo video tasks whenever the reference is a
> stable file: a library character, or a `{"path": ...}` reference. Base64 references are written
> to a new temp file per request, so they cannot reuse a pre-upload (Veo still dedupes them by
> content within the running app).

---

### 5.10 Proxy library - `/api/proxies` (since 6.2.0)

Read and control the **Proxy library** of the app (Settings → Proxy library): the proxies, which account uses
which proxy, and the proxies of the Flow verification browser. Nothing here switches proxies on its own - the
app only does what you call.

- **Reading** (`GET /api/proxies`) needs the API key only.
- **Writing** is allowed while **Allow proxy control via Webhook / MCP** is ticked on the MCP & REST API page (on by
  default). When the user unticks it every write answers `403 {"error": "...", "code": "forbidden"}`.
- **Passwords are never returned.** A proxy is shown as `[socks5] 1.2.3.4:8080` and has an `id`; use the `id` in
  every call.

`GET /api/proxies` → `200`
```json
{ "object": "list", "control": true, "checking": 0,
  "data": [ { "id": "3f9c2a71b0de", "name": "US 1", "proxy": "[http] 1.2.3.4:8080", "protocol": "http",
              "host": "1.2.3.4", "port": "8080", "has_auth": true, "country": "US",
              "check": { "ok": true, "ms": 420, "error": "", "checked_at": 1797260000 },
              "used_by": [ { "provider": "google", "account": "a@x.com", "enabled": true } ] } ],
  "auth_browser": ["3f9c2a71b0de"],
  "accounts": [ { "provider": "google", "account": "a@x.com", "proxy_id": "3f9c2a71b0de", "enabled": true },
                { "provider": "muse", "account": "m@x.com", "proxy_id": null, "enabled": false } ] }
```
`control` = writing is allowed. `checking` = proxies still being tested. `accounts` lists every account, with or
without a proxy; `enabled: false` with a `proxy_id` means the proxy is kept but switched off.

| Call | Body | Answer |
|---|---|---|
| `POST /api/proxies` | `{"proxy": "host:port:user:pass", "name": "US 1", "protocol": "http"}` or `{"proxies": [ ... ]}` (max 500; an item may be a plain string) | `{"added": [...], "exists": [...], "invalid": 0}` |
| `PUT` / `PATCH /api/proxies/{id}` | any of `{"name", "proxy", "protocol"}` | the proxy. Accounts using it follow the new address |
| `DELETE /api/proxies/{id}` | - | `{"deleted": true, "id", "detached": 2}` - accounts using it go back to a direct connection |
| `POST /api/proxies/check` | `{"proxy_ids": ["..."]}`; empty body = the whole library | `{"checking": 3}` at once. The test runs in the background: read `check` / `country` from `GET /api/proxies` once `checking` is 0 |
| `POST /api/proxies/assign` | `{"provider", "account", "proxy_id", "enabled"}` | `{"provider", "account", "proxy_id", "enabled", "note"}` |
| `POST /api/proxies/auth-browser` | `{"proxy_ids": ["..."]}` (`[]` = direct connection) | `{"auth_browser": [...], "count": 1}` |

`assign`:
- `provider`: `google` (one Google account = Flow + Vids / Pics, they always share a proxy), `meta` (Meta Vibes),
  `muse`, `dreamina`, `grok`, `openai`. `account`: exactly as listed in `accounts`.
- `proxy_id`: an id assigns it; `null` removes the proxy; leave it out to keep the current proxy.
- `enabled`: `false` keeps the proxy but stops using it, `true` uses it again.
- The change applies to the account's **next request**; a running task is not interrupted. A new IP can make the
  service ask the account to sign in again.

Proxy strings accepted: `host:port`, `host:port:user:pass`, `user:pass@host:port`, or a full URL
(`socks5://user:pass@host:port`). `protocol` (`http`, `https`, `socks5`, `socks5h`, `socks4`) is used when the
string has no scheme.

Errors: `400` (`code: invalid`), `403` (`forbidden`), `404` (`not_found`: unknown id / account), `409` (`exists`:
that proxy is already in the library, or `busy`: a check is still running).

```bash
curl http://127.0.0.1:8765/api/proxies -H "X-API-Key: YOUR_KEY"
curl -X POST http://127.0.0.1:8765/api/proxies -H "X-API-Key: YOUR_KEY" -H "Content-Type: application/json" \
  -d '{"proxy": "1.2.3.4:8080:user:pass", "name": "US 1"}'
curl -X POST http://127.0.0.1:8765/api/proxies/assign -H "X-API-Key: YOUR_KEY" -H "Content-Type: application/json" \
  -d '{"provider": "google", "account": "a@x.com", "proxy_id": "3f9c2a71b0de"}'
```

---

### 5.11 Choosing the account - `account` (since 6.2.0)

Every generate body (`/api/image/generate`, `/api/video/generate`, `/api/grok/generate`, `/api/meta/generate`,
`/api/openai/generate`) takes an optional field:

```json
{ "prompt": "...", "model": "nano_banana_2", "account": "a@x.com" }
```

- `account` = the account exactly as listed by `GET /api/accounts` (`list[].account`) or `GET /api/proxies`
  (`accounts[].account`); not case-sensitive.
- The task runs **on that account only**, so through that account's proxy (§5.10). It never fails over to another
  account: if that account is out of quota, signed out or switched off, the task fails with the usual error of that
  situation.
- The platform has no usable account with that name → `404 ACCOUNT_NOT_FOUND`. Not a string → `400 INVALID_FIELD`.
  Grok in browser-extension mode has a single account → `400 ACCOUNT_NOT_SUPPORTED`.
- **Leave it out and the app picks an account as before** (rotation, quota, fail-over).
- A pinned task whose account cannot run it (switched off, out of quota, wrong plan for the requested length or
  resolution, resting after a rate limit) fails with `409 PINNED_ACCOUNT_UNAVAILABLE - <reason>` instead of the
  pool-wide errors (`ALL_ACCOUNTS_FAILED`, `NO_..._ACCOUNT`), which stay unchanged for tasks without `account`.
- Two accounts shown with the same name (e.g. masked Dreamina emails) → `409 ACCOUNT_AMBIGUOUS`: send that account's
  `id` from `GET /api/accounts` instead.
- `GET /api/accounts` now also gives, per group, `proxy_provider` (the provider name of §5.10; `/api/proxies/assign`
  accepts `flow` / `pics` / `vids` / `meta-ai`... as well) and, per account, `proxy_id` (null = direct connection)
  and `proxy_enabled`.

Also since 6.2.0: every endpoint accepts `Authorization: Bearer YOUR_API_KEY` as well as `X-API-Key`;
`GET /api/tasks?status=failed&limit=100` (limit 1-500, default 50; rows carry `account` and, when failed,
`error_code` / `error`); `GET /api/proxies/{id}` returns one proxy; `GET /api/result/{id}` of a failed task carries
`error`, `error_code`, `error_detail`.
- The MCP tools `generate_image` / `generate_video` take the same `account` parameter.

Use it to decide which account (and so which proxy / IP) makes which kind of content.

---

### 5.12 Flow Agent - `/api/agent/*` (since 6.3.3)

Drive the **Flow Agent** page from outside: hand jobs to each Google account, answer the agent's questions, approve its
plan and collect the files. Commands join the page's own queue, so the chat shows up in the app. Needs the API key and the
MAX plan.

Each account runs **one turn at a time**; different accounts run **in parallel**. To share work out, send one job per free
account. A job sent to a busy account waits in line.

| Call | Use |
|---|---|
| `GET /api/agent/accounts` | Every account: `state` = `free` / `busy` / `resting` / `off`, the running `task_id` (`null` = started by the user in the app), open session, `deep_quota`. Also `modes`, `image_models`, `video_models`, `defaults`. Add `?refresh_quota=1` to ask Google for the deep thinking quota (runs in the background, call again a few seconds later) |
| `POST /api/agent/chat` | Send one chat turn → `202` + `task_id` |
| `POST /api/agent/answer/{task_id}` | Answer a turn that is waiting |
| `GET /api/agent/sessions?account=` | Saved sessions |
| `GET /api/agent/sessions/{session_id}` | One session: messages, plans, files |

**Body of `POST /api/agent/chat`** (unknown fields → `400 INVALID_FIELD`)

| Field | Type | Notes |
|---|---|---|
| `prompt` | string | Required unless `plan_action` is sent. `@tag` of the page's image library works |
| `account` | string | Account to run on. Empty = first free account |
| `session_id` | string | Continue this session. Empty = new session |
| `mode` | string | `standard` (default) or `deep` (deep thinking, its own quota, can take over 10 minutes). A continued session keeps its mode |
| `attachments` | array | Up to 10 images / videos: absolute path on the computer running the app, base64 / data URI, `{"path"}` or `{"data"}` |
| `plan_action` | string | Answer the waiting plan: `create` = build the whole video, `preview` = reference images first. Needs `session_id` |
| `skip_questions` | bool | `true` = the agent decides by itself, no questions |
| `approve_credits` | bool | `true` = approve every credit request of this turn |
| `image_model` / `video_model` | string | Model of the session, a name from `image_models` / `video_models` in `GET /api/agent/accounts` (an account with models of its own lists them in its row's `video_models`) |
| `image_aspect` / `video_aspect` | string | Aspect ratio, e.g. `16:9`, `9:16` |
| `image_count` / `video_count` | int | 1 to 4 results per request |

**Choosing the model.** A new session without these fields uses `defaults` from `GET /api/agent/accounts`, **not** the
settings open in the app. Once sent, the session remembers them, so later turns need not repeat them. You can also name a
model in the `prompt` ("use Omni 1.2 Flash to make..."): that is an instruction to the agent for that request only, and it wins over the session's model. Deep
thinking builds videos in code and does not use the video model. The session's models are in the task's
`agent.image_model` / `agent.video_model`.

**Follow it** with `GET /api/status/{task_id}` like any task; it adds an `agent` block:

```json
{
  "task_id": "a1b2c3d4", "type": "agent", "status": "running",
  "agent": {
    "account": "a@x.com", "session_id": "316a3d22-...", "session_title": "Hot tea", "mode": "deep",
    "stage": "question", "text": "", "waiting_for": "answer",
    "questions": [{"question_id": "1", "text": "Which colors?",
                   "choices": [{"choice_id": "1", "text": "Warm"}, {"choice_id": "2", "text": "Cool"}]}]
  }
}
```

`waiting_for` tells you what to do next:

| Value | Meaning | What to send |
|---|---|---|
| `answer` | The agent asked; the turn stands still | `{"answers": ["Warm"]}` in question order (a choice's text or your own words, `null` = skip that question), `{"answers": [{"question_id": "1", "choice_id": "2"}]}`, or `{"skip": true}` |
| `approval` | The agent asks to spend `credits` | `{"decision": "approve"}`, `"always"` (stop asking for the rest of this session; other sessions still ask) or `"reject"` |
| `plan` | The turn is `completed` with a `plan` to approve | A new turn with `session_id` + `plan_action`, or a `prompt` that changes the plan |

Without an answer the turn ends as `failed` with `408 NO_REPLY`. A turn that only talked has empty `results`; its words are in
`agent.text`.

```bash
curl http://127.0.0.1:8765/api/agent/accounts -H "X-API-Key: YOUR_API_KEY"
curl -X POST http://127.0.0.1:8765/api/agent/chat -H "X-API-Key: YOUR_API_KEY" -H "Content-Type: application/json" -d '{"prompt": "A 12 second video about the water cycle", "account": "a@x.com", "mode": "deep"}'
curl -X POST http://127.0.0.1:8765/api/agent/answer/a1b2c3d4 -H "X-API-Key: YOUR_API_KEY" -H "Content-Type: application/json" -d '{"answers": ["Warm"]}'
curl -X POST http://127.0.0.1:8765/api/agent/chat -H "X-API-Key: YOUR_API_KEY" -H "Content-Type: application/json" -d '{"session_id": "316a3d22-...", "plan_action": "create"}'
```

Refused at once (`error_code` is a word, no task is created): `400 INVALID_FIELD`, `404 ACCOUNT_NOT_FOUND`,
`404 SESSION_NOT_FOUND`, `409 ACCOUNT_UNAVAILABLE`, `409 DEEP_UNAVAILABLE`, `409 NO_PLAN_WAITING`, `409 NOT_WAITING`,
`429 DEEP_QUOTA_EXHAUSTED`, `503 NO_ACCOUNT`, `503 STARTING`, `503 AGENT_UNAVAILABLE`, `503 APP_BUSY`.

Errors while running (read from `/api/status`): `429 QUOTA_EXHAUSTED`, `429 ACCOUNT_RESTING`, `403 CAPTCHA_FAILED`,
`408 NO_REPLY`, `409 PLAN_WAITING` (the session's previous turn ended with a plan, approve it first),
`409 PREVIOUS_STEP_FAILED`, `499 STOPPED_IN_APP` (stopped in the app), `502 DOWNLOAD_FAILED`. Stop from outside with
`POST /api/stop/{task_id}` like any task.

### 5.13 Edit images and videos you already have, character voices (Flow, since 6.3.3)

These run on the Google accounts of the Flow pages, in the same queue, and are polled like every other task.

**Remove background** - `POST /api/image/generate`

```json
{"mode": "remove_background", "reference_images": [{"path": "C:/img/dog.jpg"}], "prompt": "keep the shadow under the feet"}
```

Returns **one** transparent PNG. The model redraws the picture, so small details can differ from the source. It uses the image
quota of one Nano Banana 3 image.

**Split an image into layers** - `POST /api/image/generate`

```json
{"mode": "split_layers", "layer_format": "png", "reference_images": [{"path": "C:/img/poster.png"}]}
```

| `layer_format` | `results` | `meta` |
|---|---|---|
| `png` (default) | `[0]` merged picture, `[1]` repainted background, then one transparent PNG per layer, all the same size | `layers`: `[{"index": 1, "background": true}, {"index": 2, "background": false}, ...]`, bottom first; `index` is the position in `results` |
| `svg` | `[0]` preview picture, `[1]` self-contained SVG (images embedded, text editable), then the layer image files | `svg_index`: position of the SVG; `layers`: `[{"id": "...", "background": true}, {"id": "...", "text": true}]` |

Both modes: send **exactly one** image (any file on the computer or base64; it does not have to come from Flow); `prompt` is
optional, an extra request; `model` and `aspect_ratio` are not needed; `upscale` and `count` do not apply. `remove_logo` and
`account` work as usual.

**Extend a video** - `POST /api/video/generate`

```json
{"mode": "extend", "clip_id": "a1b2c3d4", "prompt": "she turns around and smiles at @friend", "video_length": 5,
 "reference_images": [{"path": "C:/img/friend.png"}]}
```

| Field | Required | Notes |
|---|:---:|---|
| `clip_id` | ✅ | `meta.clip_id` of a completed Flow video task that has `meta.extend_available` (`min_seconds`, `max_seconds`, `videos`: the numbers of the videos that can be extended). Google lets only **PRO / ULTRA** accounts extend: a clip made on a FREE account has no `extend_available`, so pick the account with the `account` field when creating it |
| `prompt` | ✅ | What happens next |
| `video_length` | ❌ | Seconds to **add**, within `extend_available` (today 3-10, default 5). `seconds` / `duration` work too |
| `video_index` | ❌ | Which video, when that task made several (default 1) |
| `reference_images` | ❌ | Up to 3 images, named as `@name`. Library characters (`@name`) and voices work too |
| `voice` | ❌ | As in §5.2, up to 3 voices per extension |

The result is **one file**: the original followed by the new part. Resolution and aspect ratio follow the original and cannot be
changed. The job runs on the account that made the video, within the running app session. The result has its own `meta.clip_id`,
so it can be extended again or upscaled.

**Character voices** - `GET /api/voices` returns `{"data": [{"id": "achernar", "tag": "@Achernar", "gender": "female", "tone":
"soft", "pitch": "high"}, ...]}`. Give a voice to someone by writing its tag right after the image or character:

```json
{"model": "omni_flash_12", "mode": "components", "prompt": "@mia (voice: @Achernar) says: Hi! @leo (voice: @Puck) answers: Hello!",
 "reference_images": [{"path": "C:/img/mia.png"}, {"path": "C:/img/leo.png"}]}
```

A voice needs a reference image or a library character, in mode `components` or `extend`. `start_image`, `start_end_image` and
`text_to_video` take no voice.

Errors: `400 INVALID_REFERENCES` (the image jobs take exactly 1 image), `400 INVALID_FIELD`, `400 INVALID_VIDEO_LENGTH`,
`400 UNKNOWN_CLIP`, `400 CLIP_NOT_EXTENDABLE`, `400 TOO_MANY_REFERENCES`, `403 FEATURE_NOT_AVAILABLE` (not part of the current
plan), `409 CLIP_ACCOUNT_UNAVAILABLE`.

## 6. Reference image format

Every endpoint that takes images accepts them **two ways** — inline base64, or a
path to a file already on the machine running G-Labs. The `{"path": ...}` form below is uniform across
`/api/image`, `/api/video`, `/api/grok` and `/api/meta`. `/api/upscale` is different: it takes the path
as the `image_path` field (or base64 in `image`), not `{"path": ...}` (§5.6).

> ⚠️ **`path` only works when the caller and the app are on the same machine.** The
> app opens that path on its own filesystem — it never fetches it from you. A client
> on another machine (or a container) must send base64; a path that does not exist
> there fails the whole task with `reference path not found: <path>`.

Each entry of `reference_images` is one of:

1. **A base64 string** — a data URI or raw base64:
   - `"data:image/png;base64,iVBORw0KGgo..."`
   - `"data:image/jpeg;base64,/9j/4AAQ..."`
   - raw `"iVBORw0KGgo..."` (treated as PNG)
2. **An object with `data`**: `{"data": "data:image/...;base64,...", "category": "subject", "name": "red_car.png"}`
3. **An object with `path`**: `{"path": "E:/photos/red_car.png", "category": "subject"}`
   - The file is read in place — never copied, never deleted. Your originals are
     safe: only images G-Labs decoded from base64 get cleaned up after the task.
   - `name` is unnecessary here — `@tag` binding (§6.1) uses the real filename.

`category` and `name` work the same for both forms:
- `category` is optional: `subject` | `scene` | `style`. It is accepted but
  **ignored for Flow image** models (they use a single generic reference slot).
- `name` (or `filename`) is optional and applies to the **base64** form: the image's
  original filename, used to bind it in the prompt via `@<keyword>` (see §6.1).

A **bare string is always read as base64**, never as a path — base64 uses `/` and `+`,
so there is no reliable way to tell the two apart. To pass a path, use the object form.

You can mix both forms in one request.

Constraints:
- Supported decoded types: PNG, JPG/JPEG, WEBP (detected from the data-URI header;
  defaults to PNG when no header). A `path` may point at any format the engine reads.
- Decoded base64 under ~100 bytes is skipped (treated as invalid). A missing `path`,
  by contrast, **fails the task** — a typo shouldn't silently produce a render with
  one reference missing.
- Per-endpoint maximum count: **image = 10** (**Google Pics = 14**, **Meta Muse = 10**), **grok** = `i2i` 5 /
  `i2v` 14 / `i2v` with `first_frame: true` 3, **openai = 15** (the server model's cap), **Dreamina** = the model's cap,
  **video = 3** (**Omni Flash = 7** - only `components` uses more than 2; **Google Vids = 3**; **Meta Muse = 14** (server cap, `reference_videos` included): exactly 1 image = first frame, 2+ or any video = references).
  Extra entries beyond the max are dropped silently **only** for Flow image / video and Google Vids.
  Google Pics, Meta Muse, Grok, OpenAI and Dreamina reject them with `400 TOO_MANY_REFERENCES`.
- **Why `path` is worth using:** base64 inflates the payload by ~4/3 and every request
  is capped at 50 MB (§5). A local path has no size limit and skips the encode/decode
  on both sides.

### 6.1 Binding images by name with `@tag`

When a reference image has a `name` (or `filename`), you can point at it **inside the
prompt** with `@<keyword>` — the **same mechanism** as the Image / Veo pages in the app
(the webhook signal flows through those very functions, so the payload sent to the Flow
API matches what you'd get creating directly in the app).

- **Matching**: `<keyword>` is a case-insensitive **substring** of the filename (without
  extension). E.g. `name: "red_car.png"` → `@red_car`, `@car`, `@red` all hit; the first
  image in `reference_images` order wins.
- **Effect**: binds that specific image to that noun's position in the sentence (Flow
  "Mode-2" structured prompt) instead of passing all images as anonymous generic refs.
- **Scope**: works for **image (Flow)**, **video (Veo)** and **Google Vids `components`** (`omni_vids`, where a library character's name is a valid tag too), **Dreamina** (`dreamina`: reference images and Omni - a tag points to an image, video or audio by its `name`, or a library character by name); **Grok**, **OpenAI (GPT Image)**, **Google Pics** and **Meta Muse** (`meta_muse`) do **not** support `@tag` (their refs are positional).
- **Flow video (Veo / Omni Flash) - from version 6.0.8** image `@tag`s work in **every mode that has images**, exactly as the Flow web sends them:
  - `components`: `@name` points to the ingredient image with that `name`. Before 6.0.8 an image tag was only bound when the
    prompt also tagged at least one library character; with image tags alone, `@name` went out as plain text (the image was still attached).
  - `start_image` / `start_end_image`: `@name` points to the frame image itself (start / end frame) with that `name`, e.g.
    `"@luna turns to look at the @window"` with two images `luna`, `window`. Before 6.0.8 these two modes did not bind tags.
    When the end frame is dropped because the duration is out of range (Omni Flash 1.2 over 10 seconds), a tag pointing to it stays plain text.
  - `components` + `reference_video` (Omni Flash edit-video): `@name` points to the accompanying ingredient images, and `@Name` to a
    library character (in this flow a character always goes as a picture). Before 6.0.8 this flow did not bind tags. The source video has no tag.
  - `text_to_video`: no images, so no image tags.
  - Existing requests need no change: a request without `name` or without `@` runs exactly as before.
  - `{"path": ...}`: the `@` name is the file's own name (without extension), `name` is ignored.
- Filenames are sanitized (directory components and illegal characters stripped) first.
- **Unmatched tags** stay as literal text — they never cause an error.
- **No `name`**: the image is still used as a positional reference as before (backward compatible).

**Image (Flow):**
```json
{
  "prompt": "a @red_car parked next to a @house at night",
  "reference_images": [
    {"data": "data:image/png;base64,...", "name": "red_car.png"},
    {"data": "data:image/jpeg;base64,...", "name": "house.jpg"}
  ]
}
```

**Video (Veo) — `components` mode** (combine named "ingredients"; also works for
`start_image` / `start_end_image`):
```json
{
  "prompt": "the @character walks through the @forest at dawn",
  "model": "veo_31_lite",
  "mode": "components",
  "aspect_ratio": "16:9",
  "reference_images": [
    {"data": "data:image/png;base64,...", "name": "character.png"},
    {"data": "data:image/jpeg;base64,...", "name": "forest.jpg"}
  ]
}
```

### 6.2 Meta AI named reference fields

**Meta AI (`/api/meta/generate`) does NOT use the `reference_images` list.** It has
dedicated named fields. Each takes **either** a base64 string in the same forms as §6
(data URI or raw base64; PNG/JPG/WEBP; <~100 bytes skipped) **or** `{"path": "..."}`,
with the same same-machine caveat:

| Field | Mode | Role |
|-------|------|------|
| `character_image` (or `subject_image`) | `i2i`, `i2v` | Character / subject component |
| `scene_image` | `i2i`, `i2v` | Scene component |
| `style_image` | `i2i`, `i2v` | Style component |
| `start_image` | `i2v` | Start frame (since 6.3.0 not required when component images are sent) |
| `end_image` | `i2v` | End frame (optional; enables start→end interpolation) |

- **i2i** uses any combination of `character_image` / `scene_image` / `style_image`
  (at least one).
- **i2v** uses `start_image` (and optionally `end_image`), or (since 6.3.0) `character_image` / `scene_image` /
  `style_image` without `start_image` (components to video). With neither a start frame nor a component the
  request is refused.
- `t2i` / `t2v` take **no** images — any sent are ignored.
- There is **no `@tag`** binding for Meta AI; the field name determines the role.

---

### 6.3 Library characters and `use_characters`

Characters of the library (Settings → Characters, or `/api/characters` §5.8) are used when
**characters are in use** for the task: `use_characters: true`, or - when the field is omitted -
the app's global Characters switch. `use_characters: false` ignores them for that task even when
the switch is on. The choice applies to that task only.

- **Image (Flow)** and **Video (Veo / Omni Flash)**: `@Name` (exact name, case-insensitive) uses the
  character - its picture as a reference image, or its Flow entity when it has a custom voice
  (video `components`). Characters take the reference slots your own images leave free.
  `components` with only `@Name` (no `reference_images`) is accepted when the prompt tags at least
  one library character.
- **Google Vids `components`**: `@Name` adds the picture as an ingredient (§5.2).
- **Dreamina** (image reference mode and Omni): `@Name` adds the character's picture as a reference
  after your images whenever characters are in use - the app switch alone is enough, an explicit
  `use_characters: true` is not required (unlike Pics / Muse). `use_characters: false` turns it off
  for the task. When `mode` is omitted, a prompt that names a library character turns
  `text_to_image` into `image_to_image`.
- **Google Pics / Meta Muse**: only with `use_characters: true` in the request (the app switch alone
  does not apply here, so existing integrations keep their behaviour). No `@tag` needed - every
  character the prompt names (Pics / Muse page rule, global match mode) is added after your images,
  free slots only (§5.1).
- Grok, Meta AI (`/api/meta/generate`), OpenAI and Upscale do not use the library (the field is
  ignored).

```json
{ "prompt": "@Luna reads a book by the fire", "model": "nano_banana_2", "use_characters": true }
```

## 7. Responses & status reference

### POST generate → `202`
```json
{ "task_id": "abc12345", "status": "pending", "message": "...", "poll_url": "/api/status/abc12345" }
```

### GET `/api/status/{task_id}` → `200`
- `pending` / `running`: `{ task_id, type, status, prompt, created_at }`
- `type`: `image`, `video`, `grok`, `vibes` (a Meta AI task), `openai`, `upscale` or `preupload` (§5.9;
  also carries `progress` `{done, total, info}`).
- `completed`: adds `results` (array of file URLs) and `completed_at` (unix seconds); a
  Google Vids task also adds `meta` (§5.2), a Google Pics task too (§5.1), and a Meta Muse task adds `meta`
  `{mode, aspect_ratio, count, account, partial}` (§5.1 / §5.2).
- `failed`: adds `error_code` (int), `error` (string), `error_detail` (string).
- Since 6.2.0, any finished task may also carry `proxy` = `{"provider", "account", "id", "proxy"}`: the account and
  proxy it ran on (`id` / `proxy` are `null` on a direct connection; `id` is the proxy id of §5.10). A task that
  failed **because of its proxy** also carries `proxy_error` = `{"kind": "dead" | "auth", "http_status", "proxy_id"}`
  (`dead` = the proxy could not be reached, `auth` = it refused the login). These are extra fields: `error_code`,
  `error` and `error_detail` are unchanged. Grok tasks do not report `proxy`.
- Unknown task id → `404 {"error": "Task <id> not found"}`. The server keeps the 200 most
  recent **finished** tasks; older ones are dropped and then answer `404` too.

### GET `/api/result/{task_id}` → `200`
- If not yet completed: `{ task_id, status, message: "Task not yet completed" }` — this also
  applies to a `failed` task, which gets **no** error fields here: read them from
  `GET /api/status/{task_id}`.
- If completed: `{ task_id, status: "completed", results: [...], completed_at }` (plus `meta`
  for Google Vids / Google Pics / Meta Muse).

### GET `/api/health` → `200`
```json
{ "status": "ok", "server": "G-Labs Webhook", "uptime": 123, "tasks_pending": 0, "tasks_running": 1 }
```

### GET `/api/tasks` → `200`
```json
{ "tasks": [ { "task_id": "...", "type": "image", "status": "completed", "prompt": "first 50 chars...", "created_at": 1707782400.0 } ] }
```
(Newest first, max 50.)

### GET `/api/accounts` (= `/v1/accounts`) → `200`
The accounts the webhook **can pick right now** on every provider and how many jobs run at once - so a client can
size its own concurrency. Available since 6.0.4. Each provider is split by `type` (`image` / `video`) because an account's
Image / Video columns are switched separately.

```json
{
  "object": "list",
  "threads_per_account": 5,
  "tasks_running": 3,
  "tasks_pending": 0,
  "data": [
    {
      "provider": "flow", "owned_by": "google-flow", "type": "video", "endpoint": "/api/video/generate",
      "accounts": 2, "threads_per_account": 5, "max_concurrent": 10, "running": 0,
      "list": [
        {"account": "a@gmail.com", "usable": true, "tier": "ULTRA"},
        {"account": "b@gmail.com", "usable": true, "tier": "PRO"},
        {"account": "c@gmail.com", "usable": false, "reason": "token_expired", "tier": "PRO"}
      ]
    },
    {
      "provider": "vids", "owned_by": "google-vids", "type": "video", "endpoint": "/api/video/generate",
      "accounts": 1, "threads_per_account": 5, "max_concurrent": 5, "running": 2,
      "list": [{"account": "a@gmail.com", "usable": true, "seconds_left": 480, "running": 2}]
    }
  ]
}
```
- `accounts` = usable accounts at call time; `max_concurrent` = `accounts` × `threads_per_account` - the exact cap
  G-Labs applies to that provider. Sending more is not an error, the extra jobs wait in the G-Labs queue.
- The top-level `threads_per_account` is the webhook-wide factor (server-provided, MAX plan; `0` = config not
  received). Dreamina and Grok have their own figure, so always read the one inside each group.
- `owned_by` matches the field of the same name in `/v1/models`: join a model to its account group with
  `owned_by` + `type`.
- `reason` when `usable: false`: `disabled` (switched off), `image_off` / `video_off` (column unticked),
  `token_expired`, `expired` (session ended), `quota` (runs / seconds / credit used up), `limited` (Grok resting
  after a limit, with `limited_until`), `no_access` (feature not granted / plan lacks the model), `not_connected` (Grok in extension mode: the extension is not connected).
- Extra fields per provider: `tier` (Flow), `runs_left` (Pics; absent = never read), `seconds_left` (Vids), `plan`
  (GPT Image), `running` (webhook jobs running on that account), `mode` (Grok: `accounts` / `extension`).
- **No cache**: every call is computed from the account files and the app's live run state, so an account that
  expired, was switched off, ran out of quota or was just added shows up on the next call. Nothing is pushed:
  call it again before each batch (or every 30-60 s during a long run) and follow `max_concurrent`.
- Flow's daily quota is only known once Google refuses; such an account leaves the usable list when the app
  unticks its column (the "auto-disable accounts that hit their limit" switch).
- Local upscale uses no account: `accounts: 0`, `max_concurrent: 1`.

### GET `/api/models` (= `/v1/models`) → `200`
Every model the webhook runs - Flow image / video, Google Pics, Google Vids, Meta Muse, Grok, Meta AI,
GPT Image, Dreamina, local upscalers - in the **OpenAI "list models" format**, so an OpenAI client reads it
as is and a client builds its pickers and limits from it instead of hard-coding a list. Values come from
the same config the pages use (mostly sent by the G-Labs server), so new, renamed or retired models show
up without a new client build. A provider whose config has not arrived (or is not in your plan) is
absent rather than guessed. Auth: `X-API-Key`, or `Authorization: Bearer <key>` like OpenAI.
```json
{ "object": "list",
  "data": [
    { "id": "flow/veo_31_lite", "object": "model", "created": 0, "owned_by": "google-flow",
      "name": "Veo 3.1 Lite", "type": "video",
      "endpoint": "/api/video/generate", "params": { "model": "veo_31_lite" },
      "modes": ["text_to_video", "start_image", "start_end_image", "components"],
      "aspect_ratios": ["16:9", "9:16"], "resolutions": ["720p", "1080p", "4K"],
      "durations": [4, 6, 8], "component_durations": [8], "max_reference_images": 3,
      "reference_binding": "tag", "end_frame": true,
      "requires": { "4K": "ULTRA", "durations": { "ULTRA": [4, 6] } } },
    { "id": "dreamina/video/dreamina_seedance_40", "object": "model", "created": 0, "owned_by": "dreamina",
      "name": "Dreamina Seedance 2.0 Fast", "type": "video",
      "endpoint": "/api/video/generate", "params": { "model": "dreamina", "dreamina_model": "dreamina_seedance_40" },
      "modes": ["text_to_video", "image_to_video", "omni"], "duration_range": [4, 15], "...": "..." }
  ],
  "retired": { "flow/veo_31_fast": "flow/veo_31_lite" } }
```
- `id` = `<provider>/<model>`. To run a model, POST to `endpoint` with the fields in `params` added to your body.
- `type`: `image`, `video` or `upscale`. `owned_by`: `google-flow`, `google-pics`, `google-vids`, `google-gemini`, `meta-muse`,
  `grok`, `meta-ai`, `openai`, `dreamina`, `local`.
- Limits (present only when they apply): `modes`, `aspect_ratios`, `resolutions`, `durations` (allowed
  `video_length` values) or `duration_range` ([shortest, longest]), `component_durations` (Flow `components`),
  `max_reference_images`, `max_frames`, `end_frame` (takes an end frame), `counts`, `qualities`, `upscale`,
  `keep`, `scale_range`, `reference_video_max_seconds`, `thinking_levels` + `default_thinking_level` (Flow image models
  that take the `thinking_level` field).
- Since 6.3.0: `counts` is also on Flow video models (`[1, 2, 3, 4]`) and `grok/image`; `muse/video` has
  `reference_video_formats`, `reference_audio_formats` (accepted file extensions of reference videos / audio, from
  the server's list; absent when that list is empty) and `video_modes` (the `video_mode` values); `grok/video` has
  `sound: true` (takes the `sound` field); `grok/image` has `speed_mode: true`; `meta/video` has `extend_10s: true`;
  `vids/omni_vids` also lists the mode `video_to_video`.
- `reference_binding`: `tag` = images bind by `@name` (§6.1), `position` = in the order sent, `named` = the
  Meta AI named fields (§6.2).
- `requires`: plan needs, e.g. `{"model": "ULTRA"}`, `{"4K": "ULTRA"}`, `{"durations": {"ULTRA": [4, 6], "paid": [11, 12]}}`.
- `dreamina`: the raw Dreamina entry (`modes`, `secs`, `omni` caps per kind, `accounts`, `live` - `false` = the
  page's built-in list because the live one could not be loaded).
- `openai_endpoints`: the OpenAI-compatible endpoints (§12) that take this `id` as `model`.
- `retired`: ids Google retired → their replacement (`null` = none); those ids return `400 MODEL_RETIRED`.
- `GET /v1/models/{id}` (id URL-encoded) → one entry; unknown → `404`
  `{"error": {"message": "...", "type": "invalid_request_error", "param": "model", "code": "model_not_found"}}`.

### POST `/api/stop` (or `/api/stop/{task_id}`) → `200`
```json
{ "stopped": ["a1b2c3d4", "e5f6a7b8"], "skipped": [], "count": 2 }
```
`stopped` = tasks that were pending / running and are now `failed` (`499 STOPPED_BY_CLIENT`);
`skipped` = tasks named explicitly that had already finished. An unknown `task_id` → `404`.
The call needs the API key only. A body that is not a JSON object → `400 {"error": "Body must
be a JSON object"}`; a body over 64 KB → `413` — neither ever stops anything.

### Error responses
| HTTP | Body | When |
|------|------|------|
| `400` | `{"error": "Empty body"}` | POST with no body |
| `400` | `{"error": "Invalid Content-Length"}` | Malformed `Content-Length` header |
| `401` | `{"error": "Invalid or missing API key"}` | Missing/invalid `X-API-Key` |
| `403` | `{"error": "Webhook requires MAX plan"}` | Server reachable but the license is not MAX |
| `404` | `{"error": "Not found"}` | Unknown route |
| `404` | `{"error": "Task <id> not found"}` | Unknown task in status/result/stop |
| `404` | `{"error": "File not found: <name>"}` | Unknown/expired file |
| `413` | `{"error": "Payload too large (max 52428800 bytes)"}` | Body over the **50 MB** cap — see §5 |
| `500` | `{"error": "Failed to read file"}` | Result file exists in the registry but could not be read |
| `400` / `404` / `409` | `{"error": "...", "error_code": "NAME_TAKEN"}` | Character library / pre-upload calls (§5.8, §5.9) answer synchronously with a named `error_code` |
| `409` | `{"error": "A pre-upload is already running ...", "error_code": "BUSY"}` | A pre-upload is already going |

These are **transport-level** failures returned by the `POST`/`GET` itself. A request
that gets past them returns `202` and any later problem shows up as a `failed` task
with `error_code` / `error` (§8) — not as an HTTP error.

---

## 8. Error codes (`error_code` / `error` / `error_detail`)

When a task fails, the status response carries three fields:

- **`error_code`** — an integer. For upstream API errors it mirrors the HTTP-style
  status (`400`, `403`, `429`, `500`, …). **`429` means quota / rate limit**
  (e.g. daily generation quota reached). It is `0` when no numeric code applies
  (e.g. validation errors, "no accounts").
- **`error`** — a human-readable status/message. For known upstream statuses it is
  the stable English status (e.g. `PERMISSION_DENIED`, `RESOURCE_EXHAUSTED`). For
  friendly messages (quota, upscale failure, timeout) the text follows the **app's
  UI language** (e.g. Vietnamese if the app is set to Vietnamese).
- **`error_detail`** — the full original error string (e.g. `"429: Daily image quota exhausted (user@gmail.com)"`).

Common cases:

| `error_code` | Meaning | Typical `error` |
|:---:|---------|-----------------|
| `429` | Daily quota reached / rate limited | quota message (account email included) |
| `403` | Permission denied / session issue | `PERMISSION_DENIED` |
| `400` | Invalid request / prompt policy violation | `INVALID_ARGUMENT`, policy message |
| `500` | Upstream server error | `INTERNAL` / `HTTP_500` |
| `0` | Validation / environment error | `No active accounts available`, `Missing required field: prompt`, `Invalid mode '...'`, upscale-failed message, `Timeout: no result generated`, `Task timed out (no completion signal received)` (the stuck-task watchdog) |

> Tip for programmatic handling: branch on `error_code` (language-independent).
> Use `error` / `error_detail` for human-facing logs. `error_code == 429` is the
> signal to back off / rotate accounts / retry later.
>
> Named codes carry an explanation after them: `error` is everything after `"<code>: "`,
> e.g. `"INVALID_MODE — omni_vids supports text_to_video, …"`. Match the **start** of
> `error` (`error.startswith("INVALID_MODE")`), never the whole string.

Notes specific to this app:
- **Video** that requests a resolution it cannot produce (e.g. `4K` without an
  ULTRA account) → `failed`.
- **Image** that requests `upscale` (`2K`/`4K`/`8K`) that cannot be produced → `failed`
  with the upscale reason (it does not return the smaller base image).
- **Upscale** has its own codes (`503 ENGINE_MISSING`, `503 NO_VULKAN_DEVICE`,
  `507 GPU_OUT_OF_MEMORY`, `400 UNKNOWN_MODEL`, …) — see the table in §5.6. It never
  returns `429`: there is no quota to exhaust.
- **Meta AI**: an expired account cookie → `failed` `401` (`Meta cookie expired`);
  quota reached → `429` (`Meta quota exhausted`); no enabled Meta account for the
  requested kind → `error_code 0` (`No enabled Meta account for image/video`);
  nothing produced → `Meta produced no output`.
- **Any task** stopped through `POST /api/stop` → `failed` with `499` / `STOPPED_BY_CLIENT`.
- **Flow Video** (Veo / Omni Flash): missing `model` → `400 MISSING_MODEL`; a model Google retired →
  `400 MODEL_RETIRED` (`error` names the replacement id, e.g. `use 'veo_31_lite'`).
- **Google Vids** (`omni_vids`): request rejected → `400` `INVALID_MODE` / `INVALID_RESOLUTION` /
  `INVALID_VIDEO_LENGTH` / `INVALID_ASPECT_RATIO` / `INVALID_FIELD` / `MISSING_REFERENCE` /
  `UNKNOWN_CLIP` / `ALREADY_UPSCALED`; plan too low → `403 PLAN_REQUIRED`; server config missing →
  `503 VIDS_CONFIG` / `503 RUNTIME_CONFIG`; no account with enough seconds → `503 NO_VIDS_ACCOUNT`;
  all accounts busy for 15 min → `503 NO_FREE_SLOT`; after a failure no other account could take the task → `502 ALL_ACCOUNTS_FAILED` (otherwise the last account's own error below);
  a job's own failure → `401 VIDS_COOKIE_EXPIRED`, `429 VIDS_QUOTA_EXHAUSTED`, `429 RATE_LIMITED`,
  `400 CONTENT_POLICY`, `400 BAD_REQUEST`, `400 CLIP_GONE` (upscale), `409 CLIP_ACCOUNT_UNAVAILABLE`
  (upscale), `504 VIDS_TIMEOUT` (no answer after the request was sent - seconds may have been
  charged, so it is NOT retried), `502 UPSTREAM`, `502 NO_OUTPUT`; the webhook server stopped while
  the task waited or ran → `503 SERVER_STOPPED`.
  `video_to_video` adds: `400 MISSING_REFERENCE` (no `reference_video`), `400 INVALID_VIDEO_FORMAT`
  (not mp4 / m4v / mov / webm), `400 BAD_VIDEO` (length / frame size cannot be read),
  `400 VIDEO_TOO_LONG` (longer than the server limit), `503 NO_VIDS_PAID_ACCOUNT` (no enabled account
  with enough paid-plan seconds) and `429 VIDS_PAID_SECONDS_REQUIRED` (the job needs paid-plan
  seconds and no account has enough).
- **Gemini** (`gemini`): request rejected → `400` `INVALID_MODE` / `MISSING_REFERENCE` / `TOO_MANY_REFERENCES` / `INVALID_REFERENCE` /
  `REFERENCE_TOO_LARGE` / `INVALID_ASPECT_RATIO` / `INVALID_RESOLUTION` / `INVALID_VIDEO_LENGTH` / `INVALID_COUNT` / `INVALID_FIELD`; plan too low →
  `403 PLAN_REQUIRED`; no usable account left → `503 NO_GEMINI_ACCOUNT`; the account has not passed Gemini's opening screen → `403 GEMINI_SETUP_REQUIRED`; waited too
  long → `503 NO_FREE_SLOT`; every account failed → `502 ALL_ACCOUNTS_FAILED`; a job's own failure → `401 GEMINI_SIGNED_OUT`, `429 GEMINI_QUOTA_EXHAUSTED`,
  `503 GEMINI_PROFILE_BUSY`, `503 GEMINI_CAPTCHA` (Google asks the account to pass a CAPTCHA: open Gemini with that account and solve it), `504 GEMINI_TIMEOUT` (already sent, not resent), `400 CONTENT_POLICY`, `502 DOWNLOAD_FAILED`, `502 UPSTREAM` (at most 2
  accounts were tried), `503 GEMINI_CONFIG`.
- **Google Pics** (`nano_pics`): request rejected → `400` `INVALID_MODE` / `MISSING_REFERENCE` /
  `TOO_MANY_REFERENCES` / `INVALID_ASPECT_RATIO` / `INVALID_KEEP` / `INVALID_FIELD`; plan too low →
  `403 PLAN_REQUIRED`; server config missing → `503 PICS_CONFIG` / `503 RUNTIME_CONFIG`; no usable
  account with runs left → `503 NO_PICS_ACCOUNT`; all accounts busy for 15 min → `503 NO_FREE_SLOT`;
  after a failure no other account could take the task → `502 ALL_ACCOUNTS_FAILED` (otherwise the
  last account's own error below); a job's own failure → `401 PICS_COOKIE_EXPIRED`,
  `403 PICS_NO_ACCESS` (the account cannot use Google Pics; it stays on), `504 PICS_TIMEOUT` (the
  request was sent but no answer came back — the run may have been charged, so it is NOT retried
  and not moved to another account),
  `429 PICS_QUOTA_EXHAUSTED`, `429 RATE_LIMITED`, `400 CONTENT_POLICY`, `400 BAD_REQUEST`,
  `502 UPSTREAM`, `502 NO_OUTPUT`; the webhook server stopped → `503 SERVER_STOPPED`.
- **Meta Muse** (`meta_muse`, image and video): request rejected → `400` `INVALID_MODE` /
  `MISSING_REFERENCE` / `TOO_MANY_REFERENCES` (over the server caps - today 10 for images, 14 for video) /
  `INVALID_REFERENCE` / `REFERENCE_TOO_LARGE` / `INVALID_FIELD` (`reference_videos`, §5.2) /
  `INVALID_ASPECT_RATIO` / `INVALID_COUNT` / `INVALID_VIDEO_LENGTH`; server config not received →
  `503 MUSE_CONFIG`; plan too low → `403 PLAN_REQUIRED`; no enabled Muse account with quota left →
  `503 NO_MUSE_ACCOUNT`; all accounts busy for 15 min → `503 NO_FREE_SLOT`; every account tried
  failed → `502 ALL_ACCOUNTS_FAILED`; a job's own failure → `401 MUSE_COOKIE_EXPIRED`,
  `403 MUSE_DISCONNECTED` (Meta disconnected Muse on the account), `403 MUSE_REGION_BLOCKED` (Muse
  blocks this generation for the account's country / region), `429 MUSE_QUOTA_EXHAUSTED`,
  `504 MUSE_TIMEOUT` (no result after the request was sent - the tokens may have been spent, so it
  is NOT retried), `400 CONTENT_POLICY` (Muse answered without an image / video),
  `502 DOWNLOAD_FAILED`, `502 UPSTREAM`, `502 NO_OUTPUT`; the webhook server stopped →
  `503 SERVER_STOPPED`.
- **Dreamina** (`dreamina`, image and video): request rejected → `400` `INVALID_MODE` /
  `INVALID_MODEL` / `INVALID_FIELD` / `MISSING_REFERENCE` / `TOO_MANY_REFERENCES` /
  `INVALID_ASPECT_RATIO` / `INVALID_RESOLUTION` / `INVALID_VIDEO_LENGTH` / `INVALID_COUNT` /
  `INVALID_QUALITY`; plan too low → `403 PLAN_REQUIRED`; no usable Dreamina account →
  `503 NO_DREAMINA_ACCOUNT`; thread cap not received from the server → `503 RUNTIME_CONFIG`; every
  account busy for 15 minutes → `503 NO_FREE_SLOT`; every account tried failed →
  `502 ALL_ACCOUNTS_FAILED`; the job itself failed → `401 DREAMINA_COOKIE_EXPIRED`,
  `429 DREAMINA_CREDIT` (not enough credit), `503 DREAMINA_CONFIG`, `403 DREAMINA_PLAN` (no account's plan can
  use this model - free accounts only get a few models), `409 DREAMINA_NO_UNLIMITED` (Prefer
  Unlimited runs is on and no account has the offer for these settings - no credits used),
  `502 DREAMINA_FAILED` (Dreamina's
  generation failed - not re-sent), `400 CONTENT_REJECTED` (Dreamina refused the content - reference
  images or prompt - often a real person's face or banned content; not retried); webhook server
  stopped → `503 SERVER_STOPPED`.

---

## 9. Constraints, tiers, and gotchas

- **MAX plan required** to run the Webhook server.
- **Bind address.** Default `127.0.0.1` (same machine only). Set the host to
  `0.0.0.0` or a LAN IP in the Webhook tab for other machines on the network (also
  open the port in the OS firewall); result-file URLs then use that host. `127.0.0.0`
  is not a valid bind/connect address. For internet access, tunnel it yourself.
- **Accounts & tiers:**
  - Image/Video need logged-in, **enabled** Google accounts in the app.
  - `4K` / `8K` image upscale, **`4K` video**, and `veo_31_lite_relaxed` require
    **ULTRA** accounts (`1080p` video works without ULTRA). Without an eligible
    account the task is `failed`.
  - `video_length` Veo `4`/`6` needs **ULTRA**; Omni Flash 1.2 `11`–`15` needs a **non-FREE** account.
    Without one the default 8s length is used (the task still runs).
  - Accounts toggled **OFF** in the app are not used.
- **Grok** needs at least one enabled Grok account in Settings → Grok (**Accounts** run mode,
  the default), or a connected extension with a logged-in grok.com tab (**Extension** run mode,
  one account). Rotation / limit details in §5.3.
- **One result per Grok request** (the first generated image/video).
- **Meta AI** needs a logged-in, **enabled** Meta (vibes.ai) account in the app
  (Meta AI tab) — `image_enabled` for `t2i`/`i2i`, `video_enabled` for `t2v`/`i2v`.
  Accounts are used **round-robin**, with failover to the next untried account on an
  account-level failure (expired cookie / quota); concurrency = enabled accounts × the
  server's per-account job count. Since 6.0.0 no account runs more than that count; when every account
  is full the task waits up to 3 hours, then fails with `503 NO_FREE_SLOT`.
- **OpenAI (GPT Image)** needs a logged-in, **enabled** ChatGPT/OpenAI account in
  the app (GPT Image page → ChatGPT account). Accounts are used **round-robin** with
  failover to the next account on an account-level error (auth/quota/5xx). Access
  tokens are refreshed automatically before each run. Concurrency is capped at
  enabled accounts × the server's per-account job count (today 5), like every endpoint. Since 6.0.0 no
  account runs more than that count; when every account is full the task waits up to 3 hours, then
  fails with `503 NO_FREE_SLOT`. Output is capped at ~1.57 MP (no 2K/4K, no upscale).
- **Google Vids** (`omni_vids`) needs a **PLUS/MAX** plan and at least one Google
  account in Settings → Google Accounts that is ON (Video box ticked) and has seconds left. Seconds are the account's own
  quota (1 s of video = 1 s). An upscale runs only on the account that made the clip.
- **Gemini** (`gemini`) needs a **PLUS/MAX** plan and at least one Google AI Pro / Plus / Ultra account in Settings → Google Accounts with its Gemini box
  on. What is left (5-hour and weekly windows) is shown in the Gemini columns of that table.
- **Google Pics** (`nano_pics`) needs a **PLUS/MAX** plan and at least one Google account in
  Settings → Google Accounts that is ON (Image box ticked) and has Pics runs left. One task =
  one run = 1 unit of the account's Pics quota, however many images the run makes.
- **Meta Muse** (`meta_muse`) needs a **PLUS/MAX** plan and at least one enabled Muse account in
  Settings → Muse accounts with quota left. Quota = the account's Muse tokens (the weekly plan
  first, then bought tokens). Each account runs at most the server's per-account job count (today 5).
- **Dreamina** (`dreamina`) needs a **PLUS/MAX** plan and at least one enabled Dreamina account in
  Settings → Dreamina accounts (the matching Image / Video column on) with credit left. Generations are
  sent from the account's hidden Chrome (opened when needed, closed after 90 idle seconds).
- **Upscale** needs **no account and no tier** — it runs the Real-ESRGAN engine on
  your own GPU, so it consumes no credits and no quota. It does need the engine +
  models present in `bin/realesrgan/` (otherwise `503 ENGINE_MISSING`) and a
  Vulkan-capable GPU. Requests are processed **one at a time**; a burst queues up
  rather than running in parallel (several engine processes would fight over VRAM).
  Note the endpoint still sits behind the Webhook server, which is MAX-only.
- **Tasks are in-memory.** Task state and the `task_id` → result mapping live in
  the running app; they are lost if the app restarts. Submit, poll, and download
  within the same app session.
- **Files are local** and may be cleaned up over time; download promptly after
  `completed`.
- **Determinism:** the same `prompt` is not guaranteed to produce identical output.

---

## 10. End-to-end examples

### 10.1 cURL

```bash
# --- Image (basic) ---
curl -X POST http://127.0.0.1:8765/api/image/generate \
  -H "Content-Type: application/json" \
  -H "X-API-Key: YOUR_API_KEY" \
  -d '{"prompt": "a cat wearing sunglasses", "model": "nano_banana_2"}'
# → {"task_id":"abc12345","status":"pending","poll_url":"/api/status/abc12345"}

# --- Poll until done ---
curl http://127.0.0.1:8765/api/status/abc12345 -H "X-API-Key: YOUR_API_KEY"

# --- Nano Banana 3: native 2K + 8K upscale (8K needs ULTRA, app 6.1.4+) ---
curl -X POST http://127.0.0.1:8765/api/image/generate \
  -H "Content-Type: application/json" -H "X-API-Key: YOUR_API_KEY" \
  -d '{"prompt":"modern house at dusk","model":"nano_banana_3","aspect_ratio":"16:9","upscale":["2K","8K"]}'

# --- Image + reference + 4K upscale (needs ULTRA) ---
curl -X POST http://127.0.0.1:8765/api/image/generate \
  -H "Content-Type: application/json" -H "X-API-Key: YOUR_API_KEY" \
  -d '{"prompt":"modern house","model":"nano_banana_3","reference_images":["data:image/png;base64,..."],"upscale":["4K"]}'

# --- Video (start image) ---
curl -X POST http://127.0.0.1:8765/api/video/generate \
  -H "Content-Type: application/json" -H "X-API-Key: YOUR_API_KEY" \
  -d '{"prompt":"flowing water","model":"veo_31_lite","mode":"start_image","reference_images":["data:image/png;base64,..."],"resolution":["1080p"]}'

# --- Video (components + voice) ---
curl -X POST http://127.0.0.1:8765/api/video/generate \
  -H "Content-Type: application/json" -H "X-API-Key: YOUR_API_KEY" \
  -d '{"prompt":"she says hello","model":"veo_31_lite","mode":"components","reference_images":["data:image/png;base64,..."],"voice":"aoede"}'

# --- Grok: text → image ---
curl -X POST http://127.0.0.1:8765/api/grok/generate \
  -H "Content-Type: application/json" -H "X-API-Key: YOUR_API_KEY" \
  -d '{"prompt":"a girl swimming in a pool","mode":"t2i","aspect_ratio":"16:9"}'

# --- Grok: image → video ---
curl -X POST http://127.0.0.1:8765/api/grok/generate \
  -H "Content-Type: application/json" -H "X-API-Key: YOUR_API_KEY" \
  -d '{"prompt":"make it rain","mode":"i2v","aspect_ratio":"16:9","resolution":"720p","reference_images":["data:image/png;base64,..."]}'

# --- Meta AI: text → image ---
curl -X POST http://127.0.0.1:8765/api/meta/generate \
  -H "Content-Type: application/json" -H "X-API-Key: YOUR_API_KEY" \
  -d '{"prompt":"a cat astronaut","mode":"t2i","aspect_ratio":"1:1","count":1}'

# --- Meta AI: text → video ---
curl -X POST http://127.0.0.1:8765/api/meta/generate \
  -H "Content-Type: application/json" -H "X-API-Key: YOUR_API_KEY" \
  -d '{"prompt":"waves on a beach at dawn","mode":"t2v","aspect_ratio":"9:16","resolution":"720p"}'

# --- Meta AI: image → image (components) ---
curl -X POST http://127.0.0.1:8765/api/meta/generate \
  -H "Content-Type: application/json" -H "X-API-Key: YOUR_API_KEY" \
  -d '{"prompt":"same character in a forest","mode":"i2i","aspect_ratio":"16:9","character_image":"data:image/png;base64,...","scene_image":"data:image/png;base64,..."}'

# --- Meta AI: image → video (start + optional end) ---
curl -X POST http://127.0.0.1:8765/api/meta/generate \
  -H "Content-Type: application/json" -H "X-API-Key: YOUR_API_KEY" \
  -d '{"prompt":"pan across the scene","mode":"i2v","aspect_ratio":"16:9","resolution":"720p","start_image":"data:image/png;base64,...","end_image":"data:image/png;base64,..."}'

# --- OpenAI GPT Image: text → image ---
curl -X POST http://127.0.0.1:8765/api/openai/generate \
  -H "Content-Type: application/json" -H "X-API-Key: YOUR_API_KEY" \
  -d '{"prompt":"a modern minimalist house, golden hour","aspect_ratio":"16:9","quality":"high"}'

# --- OpenAI GPT Image: with reference images (positional, no @tag) ---
curl -X POST http://127.0.0.1:8765/api/openai/generate \
  -H "Content-Type: application/json" -H "X-API-Key: YOUR_API_KEY" \
  -d '{"prompt":"same subject on a beach","aspect_ratio":"1:1","reference_images":["data:image/png;base64,..."]}'

# --- Image with a reference read from disk (same machine, no base64) ---
curl -X POST http://127.0.0.1:8765/api/image/generate   -H "Content-Type: application/json" -H "X-API-Key: YOUR_API_KEY"   -d '{"prompt":"the @car on a mountain road","reference_images":[{"path":"E:/photos/car.png"}]}'

# --- Upscale: source already on this machine (no size limit, nothing to encode) ---
curl -X POST http://127.0.0.1:8765/api/upscale/generate   -H "Content-Type: application/json" -H "X-API-Key: YOUR_API_KEY"   -d '{"image_path":"E:/photos/cat.png","scale":4,"model":"upscayl-standard-4x"}'

# --- Upscale: source sent as base64 (client on another machine) ---
curl -X POST http://127.0.0.1:8765/api/upscale/generate   -H "Content-Type: application/json" -H "X-API-Key: YOUR_API_KEY"   -d '{"image":"data:image/png;base64,...","filename":"cat.png","scale":2,"format":"png"}'

# --- Google Pics: text → image (16:9, keep 2 images, Gemini logo removed) ---
curl -X POST http://127.0.0.1:8765/api/image/generate -H "Content-Type: application/json" -H "X-API-Key: YOUR_API_KEY" \
  -d '{"prompt":"a red fox in the snow","model":"nano_pics","aspect_ratio":"16:9","keep":2}'

# --- Google Pics: image → image (reference read from disk) ---
curl -X POST http://127.0.0.1:8765/api/image/generate -H "Content-Type: application/json" -H "X-API-Key: YOUR_API_KEY" \
  -d '{"prompt":"the same girl in a cafe","model":"nano_pics","mode":"image_to_image","reference_images":[{"path":"E:/photos/girl.png"}]}'

# --- Google Vids: text → video (1080p portrait, 5 s) ---
curl -X POST http://127.0.0.1:8765/api/video/generate -H "Content-Type: application/json" -H "X-API-Key: YOUR_API_KEY" \
  -d '{"prompt":"a cat walking on a wall at sunset","model":"omni_vids","mode":"text_to_video","aspect_ratio":"9:16","resolution":["1080p"],"video_length":5}'

# --- Google Vids: upscale the clip of a completed task (clip_temp_id from its meta) ---
curl -X POST http://127.0.0.1:8765/api/video/generate -H "Content-Type: application/json" -H "X-API-Key: YOUR_API_KEY" \
  -d '{"model":"omni_vids","mode":"upscale","clip_temp_id":"ABCD...WXYZ"}'

# --- Meta Muse: text → image (16:9, 2 images) ---
curl -X POST http://127.0.0.1:8765/api/image/generate -H "Content-Type: application/json" -H "X-API-Key: YOUR_API_KEY" \
  -d '{"prompt":"a red fox in the snow","model":"meta_muse","aspect_ratio":"16:9","count":2}'

# --- Meta Muse: components → video (1 video + 1 image as references, 6 s) ---
curl -X POST http://127.0.0.1:8765/api/video/generate -H "Content-Type: application/json" -H "X-API-Key: YOUR_API_KEY" \
  -d '{"prompt":"the old man from the image slices peppers in the kitchen from the video","model":"meta_muse","aspect_ratio":"16:9","video_length":6,"reference_videos":[{"path":"D:/clips/kitchen.mp4"}],"reference_images":[{"path":"D:/refs/old_man.jpg"}]}'

# --- Meta Muse: image → video (first frame, 8 s, 9:16) ---
curl -X POST http://127.0.0.1:8765/api/video/generate -H "Content-Type: application/json" -H "X-API-Key: YOUR_API_KEY" \
  -d '{"prompt":"slow push in, steam rising","model":"meta_muse","mode":"image_to_video","aspect_ratio":"9:16","video_length":8,"reference_images":["data:image/png;base64,..."]}'

# --- Dreamina: text → image (Seedream 5.0 Lite, 2 images 16:9) ---
curl -X POST http://127.0.0.1:8765/api/image/generate -H "Content-Type: application/json" -H "X-API-Key: YOUR_API_KEY" \
  -d '{"prompt":"a red fox in the snow","model":"dreamina","dreamina_model":"high_aes_general_v50","aspect_ratio":"16:9","count":2}'

# --- Dreamina: Omni (image + video + audio references, @tag) ---
curl -X POST http://127.0.0.1:8765/api/video/generate -H "Content-Type: application/json" -H "X-API-Key: YOUR_API_KEY" \
  -d '{"prompt":"@luna dances to @beat, camera like @move","model":"dreamina","mode":"omni","video_length":5,"reference_images":[{"path":"D:/refs/luna.png"}],"reference_videos":[{"path":"D:/clips/move.mp4"}],"reference_audios":[{"path":"D:/audio/beat.mp3"}]}'

# --- Models you can use (with their limits) ---
curl http://127.0.0.1:8765/api/models -H "X-API-Key: YOUR_API_KEY"

# --- Omni Flash 1.2: start + end frame, 6 s ---
curl -X POST http://127.0.0.1:8765/api/video/generate -H "Content-Type: application/json" -H "X-API-Key: YOUR_API_KEY" \
  -d '{"prompt":"the door slowly opens","model":"omni_flash_12","mode":"start_end_image","video_length":6,"reference_images":["data:image/png;base64,...","data:image/png;base64,..."]}'

# --- Dreamina: image → video (first frame, Seedance 2.0 Fast, 720p, 5 s) ---
curl -X POST http://127.0.0.1:8765/api/video/generate -H "Content-Type: application/json" -H "X-API-Key: YOUR_API_KEY" \
  -d '{"prompt":"she turns and smiles","model":"dreamina","dreamina_model":"dreamina_seedance_40","mode":"image_to_video","resolution":"720p","video_length":5,"reference_images":[{"path":"D:/refs/luna.png"}]}'

# --- Stop one task / stop everything ---
curl -X POST http://127.0.0.1:8765/api/stop/abc12345 -H "X-API-Key: YOUR_API_KEY"
curl -X POST http://127.0.0.1:8765/api/stop -H "X-API-Key: YOUR_API_KEY"

# --- Character library: add, list, rename, delete ---
curl -X POST http://127.0.0.1:8765/api/characters \
  -H "Content-Type: application/json" -H "X-API-Key: YOUR_API_KEY" \
  -d '{"name": "Luna", "image": {"path": "E:/chars/luna.png"}, "voice_preset_id": "kore"}'
curl http://127.0.0.1:8765/api/characters -H "X-API-Key: YOUR_API_KEY"
curl -X PATCH http://127.0.0.1:8765/api/characters/Luna \
  -H "Content-Type: application/json" -H "X-API-Key: YOUR_API_KEY" \
  -d '{"new_name": "Selene"}'
curl -X DELETE http://127.0.0.1:8765/api/characters/Selene -H "X-API-Key: YOUR_API_KEY"

# --- Use the library for this task only (app switch untouched) ---
curl -X POST http://127.0.0.1:8765/api/image/generate \
  -H "Content-Type: application/json" -H "X-API-Key: YOUR_API_KEY" \
  -d '{"prompt": "@Luna reads a book by the fire", "model": "nano_banana_2", "use_characters": true}'

# --- Pre-upload every character picture to Flow, then poll the task ---
curl -X POST http://127.0.0.1:8765/api/characters/preupload \
  -H "Content-Type: application/json" -H "X-API-Key: YOUR_API_KEY" \
  -d '{"providers": ["flow"]}'

# --- Download the result file ---
curl -o out.png "http://127.0.0.1:8765/api/files/image_001.png"

# --- List recent tasks ---
curl http://127.0.0.1:8765/api/tasks -H "X-API-Key: YOUR_API_KEY"
```

### 10.2 Python (submit → poll → download)

```python
import base64, time, requests

BASE = "http://127.0.0.1:8765"
KEY  = "YOUR_API_KEY"
H    = {"X-API-Key": KEY, "Content-Type": "application/json"}

def b64(path):
    ext = "png" if path.lower().endswith(".png") else "jpeg"
    with open(path, "rb") as f:
        return f"data:image/{ext};base64," + base64.b64encode(f.read()).decode()

def generate(endpoint, body, poll=4, timeout=900):
    r = requests.post(f"{BASE}/api/{endpoint}/generate", json=body, headers=H, timeout=30)
    r.raise_for_status()
    task_id = r.json()["task_id"]

    deadline = time.time() + timeout
    while time.time() < deadline:
        s = requests.get(f"{BASE}/api/status/{task_id}", headers=H, timeout=30).json()
        status = s.get("status")
        if status == "completed":
            return s["results"]                      # list of file URLs
        if status == "failed":
            raise RuntimeError(f"[{s.get('error_code')}] {s.get('error')}")
        time.sleep(poll)
    raise TimeoutError(f"task {task_id} did not finish in {timeout}s")

# Image
urls = generate("image", {
    "prompt": "a modern minimalist house, golden hour",
    "model": "nano_banana_3",
    "aspect_ratio": "16:9",
    "upscale": ["2K"],
})

# Download
for i, u in enumerate(urls):
    data = requests.get(u, timeout=120).content   # /api/files needs no key
    open(f"out_{i}{u[u.rfind('.'):]}" if '.' in u else f"out_{i}.bin", "wb").write(data)

# Image-to-Image via Grok
grok_urls = generate("grok", {
    "prompt": "same character, sunset lighting",
    "mode": "i2i",
    "aspect_ratio": "1:1",
    "reference_images": [b64("char.png")],
})
```

### 10.3 JavaScript (Node, fetch)

```js
const BASE = "http://127.0.0.1:8765";
const KEY  = "YOUR_API_KEY";
const H = { "X-API-Key": KEY, "Content-Type": "application/json" };

async function generate(endpoint, body, { poll = 4000, timeout = 900000 } = {}) {
  const r = await fetch(`${BASE}/api/${endpoint}/generate`, {
    method: "POST", headers: H, body: JSON.stringify(body),
  });
  if (!r.ok) throw new Error(`submit ${r.status}`);
  const { task_id } = await r.json();

  const end = Date.now() + timeout;
  while (Date.now() < end) {
    const s = await (await fetch(`${BASE}/api/status/${task_id}`, { headers: H })).json();
    if (s.status === "completed") return s.results;          // file URLs
    if (s.status === "failed") throw new Error(`[${s.error_code}] ${s.error}`);
    await new Promise(r => setTimeout(r, poll));
  }
  throw new Error(`task ${task_id} timed out`);
}

// Video, text-to-video
const urls = await generate("video", {
  prompt: "neon city at night, drone shot",
  model: "veo_31_lite",
  aspect_ratio: "16:9",
  resolution: ["720p"],
});
console.log(urls);
```

---

### 10.4 PowerShell on Windows (nothing to install: submit → wait → download)

The body is a UTF-8 JSON file (the fields of §5). The key comes from the `GLABS_API_KEY` environment variable or the
`-Key` parameter.

```powershell
# glabs.ps1  -  powershell -ExecutionPolicy Bypass -File glabs.ps1 -Endpoint image -Body job.json -Out output -Name scene01
param([string]$Endpoint, [string]$Body, [string]$Out = ".", [string]$Name = "result",
      [string]$Base = "http://127.0.0.1:8765", [string]$Key = $env:GLABS_API_KEY, [int]$Timeout = 2400, [int]$Poll = 5)
$ErrorActionPreference = "Stop"
$utf8 = New-Object System.Text.UTF8Encoding($false)
$h = @{ "X-API-Key" = $Key }
function Call($method, $url, $bytes) {
  $a = @{ Uri = $url; Method = $method; Headers = $h; UseBasicParsing = $true; TimeoutSec = 120 }
  if ($bytes) { $a.Body = $bytes; $a.ContentType = "application/json; charset=utf-8" }
  try { $r = Invoke-WebRequest @a; return $utf8.GetString($r.RawContentStream.ToArray()) | ConvertFrom-Json }
  catch [System.Net.WebException] {
    if (-not $_.Exception.Response) { throw "cannot reach $url - is G-Labs Studio open with the Webhook server on?" }
    $ms = New-Object System.IO.MemoryStream; $_.Exception.Response.GetResponseStream().CopyTo($ms)
    throw "HTTP $([int]$_.Exception.Response.StatusCode): $($utf8.GetString($ms.ToArray()))"
  }
}
$job = Call "POST" "$Base/api/$Endpoint/generate" ([System.IO.File]::ReadAllBytes($Body))   # body = UTF-8 JSON file
$t0 = Get-Date
while ($true) {
  Start-Sleep -Seconds $Poll
  $s = Call "GET" "$Base/api/status/$($job.task_id)"
  if ($s.status -eq "completed") { break }
  if ($s.status -eq "failed") { throw "[$($s.error_code)] $($s.error)" }
  if (((Get-Date) - $t0).TotalSeconds -gt $Timeout) { throw "task $($job.task_id) not finished after $Timeout s" }
}
New-Item -ItemType Directory -Force $Out | Out-Null
$i = 0
foreach ($u in @($s.results)) {
  $i++; $ext = [System.IO.Path]::GetExtension(([uri]$u).AbsolutePath)
  $file = Join-Path $Out ($(if (@($s.results).Count -gt 1) { "${Name}_$i" } else { $Name }) + $ext)
  Invoke-WebRequest -Uri $u -OutFile $file -UseBasicParsing -TimeoutSec 600      # /api/files needs no key
  Write-Host "saved $file"
}
```

---

## 11. Quick checklist for an integrator / AI agent

1. Start the Webhook server in the app; copy the **port** and **API key**.
2. Always send `X-API-Key` on generate/status/result/tasks/stop calls.
3. `POST /api/{image|video|grok|meta|openai}/generate` with a valid body (`prompt` required —
   except an `omni_vids` `upscale`), or `POST /api/upscale/generate` with `image_path` /
   `image` and **no** `prompt`.
4. Read `task_id` from the `202` response.
5. Poll `GET /api/status/{task_id}` every 3–5 s until `completed` or `failed`.
6. On `completed`: `GET` each URL in `results` to download the files.
7. On `failed`: inspect `error_code` (e.g. `429` = quota) and `error` / `error_detail`.
8. Respect per-model ratios, per-mode reference counts, and ULTRA-only features. Google Vids,
   Google Pics, Meta Muse and Dreamina reject an invalid value with a named `400` instead of falling back.
9. To cancel, `POST /api/stop/{task_id}` (or `/api/stop` for everything) — the task turns
   `failed` with `499 STOPPED_BY_CLIENT` at once.
10. Characters: manage them with `/api/characters` (§5.8), choose per task with `use_characters`
    (§6.3), and pre-upload their pictures with `/api/characters/preupload` (§5.9).
11. Using an OpenAI client or an "OpenAI-compatible" tool instead? Set base URL `http://<host>:<port>/v1`,
    API key = the webhook key, `model` = an id from `GET /v1/models` - then follow §12 (images come back
    in the response, videos are polled with `GET /v1/videos/{id}`).

---

## 12. OpenAI-compatible API (`/v1/*`)

A second, **parallel** API in the OpenAI format, so an OpenAI client library (Python / JS) or a tool that
speaks "OpenAI-compatible" (n8n, LiteLLM, ...) works by changing only its base URL. It does **not** replace
`/api/*`: both run through the same queue, accounts, limits and logs, and every `/v1` task is also visible in
`/api/status/{id}`, `/api/tasks` and stoppable with `/api/stop/{id}`. Existing integrations need no change.

```python
from openai import OpenAI
client = OpenAI(base_url="http://127.0.0.1:8765/v1", api_key="<your webhook API key>")
img = client.images.generate(model="flow/nano_banana_2", prompt="a red car", size="1536x1024")
print(img.data[0].url)
video = client.videos.create(model="flow/veo_31_lite", prompt="waves at sunset", seconds="8", size="1280x720")
```

- **Auth**: `Authorization: Bearer <API key>` (or `X-API-Key`). MAX plan, like `/api/*`.
- **`model`**: an `id` from `GET /v1/models` (§7) - e.g. `flow/nano_banana_2`, `flow/veo_31_lite`, `grok/video`,
  `dreamina/image/high_aes_general_v50`. The old `/api/*` value also works (`nano_banana_2`, `veo_31_lite`).
  Each catalogue entry lists the `/v1` endpoints it works with in `openai_endpoints`.
- **Errors** use the OpenAI shape, with the HTTP status of the failure:
  `{"error": {"message": "...", "type": "invalid_request_error", "param": "model", "code": "model_not_found"}}`.
  A failed generation keeps its webhook code in lower case (`400 TOO_MANY_REFERENCES` → `"code": "too_many_references"`).
- **Extensions**: any body field that is not an OpenAI field is passed unchanged to the `/api/*` request, so
  every webhook option stays available: `reference_images` (with `name` for `@tag`), `upscale`, `mode`,
  `use_characters`, `auto_fix_prompt`, `count`, `first_frame`, `reference_video`... (§5).

### 12.1 `POST /v1/images/generations` and `/v1/images/edits`

| Field | Meaning |
|------|---------|
| `model` | Catalogue id (required). A video model here → `400 model_type_mismatch`. |
| `prompt` | Required. |
| `n` | 1-10 (default 1). Each image is its own task on the queue. |
| `size` | `WIDTHxHEIGHT` or `auto`. Turned into the **nearest aspect ratio the model offers** (`1792x1024` → `16:9`; `1536x1024` → `3:2` on a model that offers `3:2`, but `4:3` on `flow/nano_banana_2`, which has no `3:2`). The output resolution is the model's own (use the `upscale` extension for Flow 2K / 4K). |
| `quality` | GPT Image (`low` / `medium` / `high`; `standard` → medium, `hd` / `auto` → high) and Dreamina. Ignored elsewhere. |
| `response_format` | `url` (default - a link to `/api/files/...`) or `b64_json`. |
| `image` / `images` (edits) | Multipart files (`image` or `image[]`, the **filename** becomes the `@tag` name) or JSON: data URI / base64 string, `{"image_url": "data:..."}`, or a `reference_images` entry. **http(s) URLs are refused** - G-Labs does not download images. Meta AI fills `character_image`, `scene_image`, `style_image` in that order. |
| `wait` (extension) | Seconds to wait for the result, 10-3600 (default 600). Past it → `504 timeout`; the message names the task ids, which keep running (poll `/api/status/{id}`). |
| `mask`, `stream` | Not supported → `400`. `background`, `style`, `output_format`, `moderation`, `user` are accepted and ignored. |

Response `200` (OpenAI shape + `task_ids`; `errors` lists the failed images when `n` > 1 and some succeeded):
```json
{ "created": 1794890977, "data": [ { "url": "http://127.0.0.1:8765/api/files/....png" } ], "task_ids": ["a1b2c3d4"] }
```

### 12.2 `POST /v1/videos`, `GET /v1/videos[/{id}[/content]]`, `DELETE /v1/videos/{id}`

| Field | Meaning |
|------|---------|
| `model`, `prompt` | Required (catalogue id; an image model → `400`). |
| `seconds` | `"8"` or `8`. Must be one of the model's `durations` / within `duration_range`, else `400 invalid_seconds`. Omitted → the model's default. |
| `size` | `WIDTHxHEIGHT` → nearest **aspect ratio** + the model's **resolution** closest to the short side (`1280x720` → 16:9, 720p). |
| `input_reference` | One image = the **first frame** (multipart file, data URI, or `{"image_url": "data:..."}`). More images → the `reference_images` extension (with `mode`, e.g. `"components"` / `"omni"`). |

`POST` returns the video object right away; request errors the webhook catches in the first seconds (bad
model, mode, image...) come back as `4xx` at once:
```json
{ "id": "0043608a", "object": "video", "model": "flow/veo_31_lite", "status": "queued", "progress": 0,
  "created_at": 1794890977, "completed_at": null, "expires_at": null, "prompt": "waves at sunset",
  "seconds": "8", "size": "1280x720", "remixed_from_video_id": null, "error": null }
```
- `status`: `queued` → `in_progress` → `completed` | `failed` (`error: {code, message}`); `progress` 0 / 50 / 100.
  A completed object also has `urls` (extension): the download links, as in `/api/status`.
- `GET /v1/videos/{id}/content` streams the MP4 (`variant=video` only). `GET /v1/videos?limit=20&order=desc&after=<id>`
  lists the videos created with `/v1/videos`.
- `DELETE /v1/videos/{id}` stops it if still running (like `/api/stop`) and removes it from the list →
  `{"id": "...", "object": "video.deleted", "deleted": true}`. Files already saved to the output folder stay.
- `remix_video_id` is not supported. Note: OpenAI marks its own video (Sora) API as shutting down on
  2026-09-24; the official SDK still has `client.videos` (with a deprecation warning) and this endpoint
  keeps its shape, which other OpenAI-compatible gateways use too.

### 12.3 How each provider reads the OpenAI fields

| Model id | Image (`/v1/images/*`) | Video (`/v1/videos`) |
|------|---------|--------|
| `flow/*` | `size` → `aspect_ratio`; images → `reference_images` (`@tag`) | no image → `text_to_video`, `input_reference` → `start_image`; `size` → `aspect_ratio` + `resolution`; `seconds` → `video_length` |
| `pics/nano_pics` | `text_to_image` / `image_to_image`, `keep: 1` | - |
| `vids/omni_vids` | - | `text_to_video` / `start_image`, `resolution`, `video_length` |
| `gemini/*` | `text_to_image` / `image_to_image` | `text_to_video` / `image_to_video`, `video_length` |
| `muse/*` | `text_to_image` / `image_to_image`, `count: 1` | `text_to_video` / `image_to_video`, `count: 1`, `video_length` |
| `dreamina/*` | `text_to_image` / `image_to_image`, `count: 1`, `quality` passed on | `text_to_video` / `image_to_video`, `count: 1`, `resolution`, `video_length` |
| `grok/*` | `t2i` / `i2i` | `t2v` / `i2v` (`input_reference` = first frame), `resolution`, `video_length` |
| `meta/*` | `t2i` / `i2i`; images fill `character_image`, `scene_image`, `style_image` | `t2v` / `i2v` (`input_reference` = `start_image`); `seconds` is ignored (fixed length) |
| `openai/*` | `size` → one of its ratios; `quality` low / medium / high | - |

Anything else (end frame, components / Omni with several images, voice, edit video, upscale 2K / 4K / 8K,
library characters) goes through the extension fields of §5 - e.g. `"mode": "components"` +
`"reference_images": [...]` on `/v1/videos`.

### 12.4 Error codes of `/v1/*`

| HTTP | `code` | When |
|------|------|--------|
| 400 | `missing_model`, `missing_prompt`, `missing_image` | Required field missing (`image` on edits) |
| 404 | `model_not_found` | `model` is not in `GET /v1/models` |
| 400 | `model_type_mismatch` | A video model on `/v1/images/*`, or an image model on `/v1/videos` |
| 400 | `invalid_size`, `invalid_seconds`, `invalid_n`, `invalid_wait`, `invalid_response_format` | Bad value (the message lists what the model takes) |
| 400 | `image_url_not_supported`, `invalid_image`, `too_many_references` | http(s) image link, unreadable image, more than one `input_reference` |
| 400 | `mask_not_supported`, `stream_not_supported`, `remix_not_supported` | OpenAI features G-Labs does not have |
| 401 / 403 | `invalid_api_key` / `plan_required` | Wrong key / plan is not MAX |
| 404 | `video_not_found`, `variant_not_available`, `file_not_found` | Unknown video id, `variant` other than `video`, file gone |
| 400 | `video_not_ready` | `/content` before the video is `completed` |
| 504 | `timeout` | Image still generating after `wait` seconds - the tasks keep running |
| 4xx / 5xx | webhook code in lower case | The generation failed: `too_many_references`, `resource_exhausted` (429), `rate_limited`, `stopped_by_client` (499)... - same causes as §8 |

### 12.5 Examples

**cURL - generate, edit (multipart), video (create → poll → download)**
```bash
KEY=<your-api-key>; BASE=http://127.0.0.1:8765/v1
curl $BASE/models -H "Authorization: Bearer $KEY"
curl $BASE/images/generations -H "Authorization: Bearer $KEY" -H "Content-Type: application/json" \
  -d '{"model": "flow/nano_banana_2", "prompt": "a red car on a beach", "size": "1536x1024"}'
curl $BASE/images/edits -H "Authorization: Bearer $KEY" \
  -F model=flow/nano_banana_2 --form-string "prompt=@car parked in front of @house" \
  -F "image[]=@car.png" -F "image[]=@house.png"
curl $BASE/videos -H "Authorization: Bearer $KEY" -H "Content-Type: application/json" \
  -d '{"model": "flow/veo_31_lite", "prompt": "waves at sunset", "seconds": "8", "size": "1280x720"}'
curl $BASE/videos/<id> -H "Authorization: Bearer $KEY"                      # until "status": "completed"
curl $BASE/videos/<id>/content -H "Authorization: Bearer $KEY" -o waves.mp4
```

**Python (official `openai` package)**
```python
import time
from openai import OpenAI
client = OpenAI(base_url="http://127.0.0.1:8765/v1", api_key="<your-api-key>", timeout=700)

img = client.images.edit(model="dreamina/image/high_aes_general_v50", prompt="@cat sleeping on @sofa",
                         image=[open("cat.png", "rb"), open("sofa.png", "rb")])
print(img.data[0].url)

video = client.videos.create(model="flow/veo_31_lite", prompt="a cat jumps", seconds="8", size="720x1280",
                             input_reference=open("cat.png", "rb"),
                             extra_body={"use_characters": False})       # any webhook extension field
while video.status in ("queued", "in_progress"):
    time.sleep(5)
    video = client.videos.retrieve(video.id)
if video.status == "completed":
    client.videos.download_content(video.id).write_to_file("cat.mp4")
else:
    print(video.error)
```

**JavaScript (official `openai` package)**
```js
import OpenAI from "openai";
const client = new OpenAI({ baseURL: "http://127.0.0.1:8765/v1", apiKey: "<your-api-key>", timeout: 700_000 });
const img = await client.images.generate({ model: "grok/image", prompt: "a lighthouse", size: "1024x1536" });
console.log(img.data[0].url);
```

### 12.6 Tips

- **`/api/*` or `/v1/*`?** Use `/v1/*` when a library or tool already speaks OpenAI. Use `/api/*` for
  everything else and for fine control of each page (all fields of §5, `202` + your own polling, no
  connection held open while an image generates).
- **Timeouts.** `/v1/images/*` holds the connection until the image is done (up to `wait`, default 600 s):
  give your HTTP client a longer timeout than `wait` (the Python example uses 700 s). Many images at once?
  Use `n` (one request) rather than many parallel requests that each wait.
- **Tools.** In a tool with an "OpenAI" credential (n8n, Make, LiteLLM, Open WebUI...), set its base URL to
  `http://<host>:<port>/v1` and the API key to the webhook key; pick the model by its catalogue id.
- **Another machine.** Use the host shown in the Webhook tab (LAN IP) in the base URL; result links use it too.
- **Extensions in SDKs.** Fields outside the OpenAI schema go in `extra_body` (Python) or as extra keys of
  the body (JS / cURL).
