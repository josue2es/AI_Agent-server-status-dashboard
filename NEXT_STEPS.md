# NEXT_STEPS — Instructions for the next agent (Opus 8)

Produced 2026-07-31 from a full code review of `dashboard.py` plus the owner's feature mandate; reconciled the same day against the merged `main` (which added the rebrand to "AI Agents Dashboard", the Model Configuration panel, and `DASHBOARD_DISK_PATH`). **Nothing in this file is implemented yet — this is the spec.** Execute in this order: **P1 → F1 → P2 → P3**. P1 items are tiny security fixes worth landing before the feature enlarges the attack surface; F1 is the main mandate.

**Terminology (important):** an **AI agent** is a per-user bot whose data lives under `/home/<user>/.openclaw/` (what the dashboard displays). A **node** is a monitored server running this same `dashboard.py` headless. Keep these words distinct in code, UI, and docs.

## Ground rules

1. Read `CLAUDE.md` first (code map, threading model, conventions). Read only the sections of `dashboard.py` a task touches.
2. Verify after every change: `python3 -m py_compile dashboard.py`. Where feasible, run locally (`DASHBOARD_DATA_DIR=./data DASHBOARD_USERS=$USER python3 dashboard.py`) and load http://localhost:8080. There is no test suite.
3. Commit per task (or per numbered sub-task for F1) with a descriptive message; push with `git push -u origin <branch>`.
4. Keep the single-file, stdlib-plus-nicegui design. All HTTP (including hub→node calls in F1) stays on `urllib` — no new dependencies, no provider SDKs.
5. If a change alters behavior or config, update `README.md`, `CLAUDE.md`, and `.env.example` in the same commit.
6. Tick the checklist below as you finish tasks.

## Task list

- [x] P1.1 Remove default password hash
- [x] P1.2 Google API key out of the URL
- [x] F1.1 Data-source seam (local vs remote)
- [x] F1.2 Node mode + JSON API + token auth
- [x] F1.3 Server registry (`servers.json`)
- [x] F1.4 Server selector on the main page
- [x] F1.5 "Add server" dialog (with AI-agents step)
- [x] F1.6 Remote actions (API test, speed test)
- [x] F1.7 Documentation update
- [x] P2.1 Configurable network interface
- [x] P2.2 Safe SQLite handling (close + WAL)
- [x] P2.3 Close cooldown races
- [x] P2.4 Fix collector cadence drift
- [x] P3.1 Memories fallback to latest file
- [x] P3.2 Refresh MODEL_OPTIONS
- [x] P3.3 Pin nicegui upper bound
- [x] P3.4 /health endpoint
- [x] P3.5 Env-list hygiene
- [x] D1.1 Speed-test CLI discovery (reported from a live install)
- [x] D1.2 Hide the agent panels on servers with no agents
- [x] D1.3 Speed-test cooldown 1 h → 3 min
- [x] D2.1 Hermes Agent workspace support
- [ ] D2.2 Hermes API key discovery (follow-up, see below)
- [x] F2.1 Machine-readable snapshot + cron fields (prerequisite for F2.2)
- [x] F2.2 Alerts with Telegram delivery
- [x] F2.3 Fleet overview grid

## P1 — Security (land these first; they are small)

### P1.1 Remove the hard-coded default password hash
- **Where:** `PASSWORD_HASH` constant (top of file).
- **Problem:** the source ships a default SHA-256 hash, so every deployment that forgets `DASHBOARD_PASSWORD_HASH` shares a known password.
- **Change:** when `DASHBOARD_PASSWORD_HASH` is unset, generate a random password on first start (`secrets.token_urlsafe(12)`), print it once to stdout/journal, and persist its hash in `DATA_DIR` (file mode 0600); reuse the persisted hash on later boots. Keep `hmac.compare_digest`. An explicitly set env var always wins.
- **Accept:** no default hash constant remains; booting without the env var logs a generated password once and that password logs in; setting the env var still works.

### P1.2 Move the Google API key out of the URL
- **Where:** `test_api`, `google` branch.
- **Problem:** the key travels as `?key=...`, which leaks into proxy/server logs.
- **Change:** drop the query param; send header `x-goog-api-key: <key>` instead.
- **Accept:** the request URL contains no key; a Google test still returns OK (or a normal HTTP error).

## F1 — Multi-server monitoring (main mandate)

**Goal:** the dashboard monitors many servers — servers running AI agents and plain servers with none. The main page gets a **server selector**; picking a server loads every metric that applies to it. A **popup dialog** (`ui.dialog`) registers new servers entirely from the UI: it asks for the info required to monitor the server, then asks whether the server runs AI agents (e.g. Hermes / Openclaw) and, if so, collects the info required for those — no CLI, no env editing, no restart.

Note: the existing multi-user aggregation (`DASHBOARD_USERS`) stays as-is; it also covers the common case of a server with a **single** agent user — nothing in F1 requires more than one.

**Architecture (decided — follow it, don't redesign):** one file, two modes selected by env `DASHBOARD_MODE`:

- **`hub`** (default — current behavior preserved): local collector + full UI, plus the selector and remote fetching. Existing deployments keep working unchanged.
- **`node`** (headless): runs `init_db` + `collector` and serves **only** a token-protected JSON API — no login page, no dashboard UI. Deployed by copying the same `dashboard.py` to each monitored server. Each node keeps its own SQLite history locally; the hub fetches on demand (no central metric storage).

Hub→node transport: HTTP JSON via `urllib` with `Authorization: Bearer <token>`, validated with `hmac.compare_digest`. Tokens are per-server random secrets (≥32 hex chars).

### F1.1 Data-source seam
- **Change:** introduce dispatch functions the UI calls for *any* server — e.g. `source_snapshot(server)`, `source_history(server, limit)`, `source_agentdata(server)`. For the local server they return exactly what the UI consumes today (`latest` copy, `fetch_history()`, and `get_cron_jobs()/get_memories()/get_issues()/get_model_config()`); for a remote server they GET the node API and return the same shapes. Do not change the data shapes the UI already renders.
- **Constraint:** remote fetches are blocking `urllib` calls — the UI refresh handlers must become async and fetch via `run.io_bound(...)` with a short timeout (~3 s), so a dead node never blocks the event loop. While refactoring, route the local file-scanning readers (`refresh_meta`'s calls) through `run.io_bound` too.
- **Accept:** with only "local" selected, the page renders identically to before, but through the seam.

### F1.2 Node mode + JSON API + token auth
- **Change:** when `DASHBOARD_MODE=node`: require `DASHBOARD_NODE_TOKEN` (refuse to start without it), skip registering `/` and `/login`, and register FastAPI routes on NiceGUI's `app`:
  - `GET /api/snapshot` → JSON-safe copy of `latest`
  - `GET /api/history?limit=720` → `fetch_history()` output
  - `GET /api/agentdata` → `{"cron": ..., "memories": ..., "issues": ..., "models": ...}` (the four agent-data readers, `models` from `get_model_config()`)
  - `POST /api/apitest` body `{"provider": ..., "model": ...}` → `test_api()` result (existing per-model cooldown enforced here, node-side)
  - `POST /api/speedtest` → `do_speedtest()` result or the rate-limit message (existing 1 h cooldown enforced here)
  - `GET /api/ping` → `{"ok": true, "mode": "node", "name": ...}` (used by the add-server dialog to validate)
  - Every route checks the Bearer token; wrong/missing token → 401.
  - Hub mode also serves these routes (so one hub can be monitored by another) — but only when `DASHBOARD_NODE_TOKEN` is set.
- **Accept:** `curl -H "Authorization: Bearer $T" :8080/api/snapshot` returns JSON; no/wrong token → 401; in node mode `/` returns 404.

### F1.3 Server registry
- **Change:** persist registered servers in `DATA_DIR/servers.json`, file mode 0600 (it contains tokens). Shape:
  ```json
  {"servers": [{"name": "web-1", "url": "http://10.0.0.5:8080", "token": "<hex>", "agents": ["hermes"]}]}
  ```
  Helpers `load_servers()` / `save_servers()`. The local server is an implicit first entry named `local` whose `agents` default to `DASHBOARD_USERS` (env stays as backward-compatible default; an `agents` override for `local` stored in the JSON wins). Enforce unique names; URLs must be http(s).
- **Accept:** registry survives restart; malformed JSON logs an error and falls back to local-only instead of crashing.

### F1.4 Server selector on the main page
- **Change:** at the top of `main_page`, a `ui.select` listing `local` + registered servers; persist the choice per browser session in `app.storage.user['server']`. On change, refresh every section from the selected source. Show only what applies:
  - System sections (CPU/RAM, network, throughput, memory/disk, top processes, security logins) — always.
  - AI-agent sections (cron jobs, Model Configuration, memories, issues) — only when the selected server has a non-empty `agents` list.
  - API test / speed test cards — local always; remote only when the node API is reachable.
  - An unreachable node renders a visible inline error in the affected cards (e.g. "node unreachable: <err>") — never an unhandled exception, never a blank page.
- **Accept:** switching servers swaps charts and cards without reload; a plain server (no agents) shows no AI-agent cards; killing a remote node degrades to inline errors.

### F1.5 "Add server" dialog (the popup menu)
- **Change:** a button in the header (e.g. ⚙ "Manage servers") opens a `ui.dialog` with a guided add-server flow:
  1. **Monitoring info:** name, base URL, node token — what's required to monitor the server.
  2. **AI-agents question, same dialog:** "Does this server run AI agents to monitor (e.g. Hermes / Openclaw)?" (toggle, default off). If **yes**, collect the info required for them: the Linux usernames running the agents (one row per user; one user is the common case, more are allowed). If **no**, the server registers as a plain server and will show only system metrics.
  3. **On save:** call the node's `GET /api/ping` with the token; only persist to `servers.json` if it validates. The selector updates immediately, no restart.
  - **Edit server:** reopen an existing entry to add/remove agent users later (covers "I forgot to add the Hermes agent" without re-registering).
  - **Remove server:** delete button per entry + confirm step.
  - Validation failures (bad URL, bad token, duplicate name, empty fields) show an inline error and persist nothing.
- **Accept:** the full add-server flow — with and without agents — works from the UI with zero CLI involvement; invalid input never mutates `servers.json`.

### F1.6 Remote actions
- **Change:** the API test and speed test buttons act on the *selected* server: local keeps today's path; remote POSTs to the node's `/api/apitest` / `/api/speedtest` via `run.io_bound`. Cooldown/ratelimit messages returned by the node are shown as-is.
- **Accept:** pressing Test with a remote server selected runs the probe *on that server* (its users' API keys), and the latency/result renders in the card.

### F1.7 Documentation update
- **Change:** update `README.md` (features; a "node mode" install section with a systemd unit variant; config table rows for `DASHBOARD_MODE`, `DASHBOARD_NODE_TOKEN`; `servers.json` description; remove the "planned, not implemented yet" marker from the roadmap section), `CLAUDE.md` (code map rows for the new sections, new invariants), and `.env.example` (new vars).
- **Security notes to include:** tokens are secrets (`servers.json` is 0600); run nodes on private interfaces or behind a firewall; hub→node traffic is plain HTTP unless proxied — recommend LAN/VPN or a TLS reverse proxy.
- **Accept:** docs match the implemented behavior; no doc claims a feature that doesn't exist.

## P2 — Robustness

### P2.1 Configurable network interface
- **Where:** `get_sys_info`, network totals block.
- **Problem:** only `eth0:`/`ens3:` match; machines with `enp0s3`, `wlan0`, etc. report 0 / "Error". Matters more once F1 deploys nodes to heterogeneous servers.
- **Change:** env `DASHBOARD_NET_IFACE` (default `auto`): on `auto`, pick the first non-`lo` interface in `/proc/net/dev` with nonzero rx bytes; otherwise match the configured name.
- **Accept:** throughput works unconfigured on a non-eth0 NIC; the env var overrides auto-detection.

### P2.2 Safe SQLite handling
- **Where:** `init_db`, `fetch_history`, `collector`, `do_speedtest`.
- **Problem:** connections leak when an `execute` raises (no try/finally); concurrent reader timers + the writer thread can hit `database is locked`.
- **Change:** wrap every connection in `contextlib.closing(...)` (or try/finally); enable WAL once in `init_db` (`PRAGMA journal_mode=WAL`).
- **Accept:** every connect path closes on error; `PRAGMA journal_mode` returns `wal`.

### P2.3 Close cooldown races
- **Where:** `run_speed_test` + `do_speedtest` globals; `run_api_test` + `apitest_times`.
- **Problem:** cooldown state is checked and set non-atomically across clients; `last_speedtest_time` is set only after success, so two near-simultaneous clicks start two ~20 s speedtests.
- **Change:** module-level `threading.Lock`; check-and-set the timestamp inside the lock *before* starting the work; roll back on failure so a retry is allowed. (After F1.2 these cooldowns also guard the POST endpoints — same lock.)
- **Accept:** two immediate clicks (or two tabs) produce one run; the second gets the rate-limit message.

### P2.4 Fix collector cadence drift
- **Where:** `collector` loop.
- **Problem:** `time.sleep(COLLECT_INTERVAL)` runs after a ~4 s blocking sample → real interval ~19–20 s; the 720-sample window is ~4 h, not the documented 3 h.
- **Change:** sleep `max(0, COLLECT_INTERVAL - elapsed)`.
- **Accept:** consecutive `metrics` timestamps ~15 s apart; README's window claim becomes accurate.

## P3 — Improvements (optional, in value order)

### P3.1 Memories fallback
`get_memories`: when today's file is missing, fall back to the newest `*.md` in `workspace/memory/`, labeled with its date, instead of "No recent memories."

### P3.2 Refresh MODEL_OPTIONS

> **Implemented for Anthropic only.** Added `claude-opus-5` and `claude-sonnet-5`, kept the 4.x entries. Google and Moonshot were left untouched: their IDs were not re-verified against those providers' docs, and the standing rule is never to guess a model ID.

Current IDs are valid but aging. Rules: exact provider model IDs only — never invent or date-suffix them. Anthropic (valid as of 2026-07): may add `claude-opus-5` and `claude-sonnet-5`; keep `claude-haiku-4-5-20251001`. Google/Moonshot: verify against their official docs first. Optionally support override env `DASHBOARD_MODELS` (JSON, same shape as `MODEL_OPTIONS`).

### P3.3 Pin dependency
`requirements.txt`: `nicegui>=2.0,<3`.

> **Deviation on implementation:** pinned `<4`, not `<3`. NiceGUI 3.x is the current major and is what a fresh `pip install` resolves to; `<3` would have forced a downgrade. The code was verified against 3.15.0. The task's intent — block an unattended major upgrade — is met.

### P3.4 /health endpoint
Unauthenticated `GET /health` → 200 + `{"status": "ok", "last_sample_age_s": ...}` from `latest`, for uptime monitors. Read-only, secret-free, available in both modes.

### P3.5 Env-list hygiene
`AGENT_USERS` and `MODEL_CONFIG_FILES` are built with bare `.split(',')` — a value like `"a, b"` yields entries with leading spaces (and trailing commas yield empty strings), which silently break path lookups. Strip each item and drop empties in both (and in any comma-list env F1 adds).

## D — Deployment findings (raised against a running install, not the original review)

### D1.1 Speed-test CLI discovery
- **Where:** `SPEEDTEST_BIN` (top of file), `speed test` section.
- **Problem:** reported from a live hub — `Speedtest failed: [Errno 2] No such file or directory: 'speedtest-ookla'`. The default binary name was one almost nobody has: Ookla's own package installs `speedtest`, and `apt install speedtest-cli` installs the unrelated Python clone (different flags, and throughput in bits/s rather than Ookla's bytes/s) under both `speedtest-cli` and `speedtest`. A missing binary also surfaced as a bare `FileNotFoundError`, with no hint of what to install.
- **Change:** `find_speedtest()` searches `speedtest`, `speedtest-ookla`, `speedtest-cli`, then `/usr/bin`, `/usr/local/bin`, `/snap/bin` (snap's dir is absent from systemd's `PATH`); `speedtest_flavor()` tells the two CLIs apart with `--version` and `do_speedtest()` sends each its own flags and reads its own JSON shape. Every failure — not found, misconfigured, timeout, non-JSON body — raises a sentence naming the cause and the fix. Resolution happens per run, so installing the CLI needs no restart. Config is now `DASHBOARD_SPEEDTEST_BIN` (auto-detect when unset), with `SPEEDTEST_BIN` still honoured; the resolved CLI is logged at startup.
- **Accept:** the panel works with either CLI installed under any of those names; with none installed the panel and the startup log both say what to install; the cooldown is not burned by a failed run.

### D1.2 Hide the agent panels on servers with no agents
- **Where:** `multi-user agent data`, `source_agentdata`, `/api/agentdata`, `apply_visibility` / `refresh_meta`.
- **Problem:** F1.4 already hid the agent panels for servers whose registry entry lists no agent users, but the local server never qualifies: `DASHBOARD_USERS` defaults to `hermes,openclaw`, so a hub that only watches other machines still claimed two agent users and rendered a column of empty boxes ("No recent memories", "None.", an empty cron table).
- **Change:** `agent_workspaces(users)` returns the subset with an actual `~/.openclaw`; `source_agentdata` and `/api/agentdata` both report it as `present`, so remote servers are judged by their own disk, not the hub's config. `apply_visibility(server, present)` hides the cron, model-config, memories and issues cards plus the API test (its keys come from the agents' auth profiles) unless the server has both configured users and a real workspace. Panels are built hidden and revealed after the first read, so nothing flashes; a fetch error keeps them up to display the error; a node too old to send `present` falls back to its configured list.
- **Accept:** on a server with no openclaw workspace the page shows only system panels; installing openclaw for a configured user brings them back within one 60 s `refresh_meta` tick, no restart; switching servers never shows the previous server's agent data.

### D1.3 Speed-test cooldown 1 h → 3 min
- **Where:** `SPEEDTEST_COOLDOWN`, `claim_speedtest`, the speed-test card title.
- **Problem:** the owner found an hour between runs unusable in practice — after a network change you want to re-measure now, not next hour. (Supersedes the `1 h cooldown` wording in F1.2 above.)
- **Change:** default 180 s, overridable with `DASHBOARD_SPEEDTEST_COOLDOWN`. The rate-limit message was minute-granular ("1 minutes" with 3 s left); `_fmt_wait()` now renders `45s` / `3m` / `2m 23s`, and the card title reports the configured value instead of a hard-coded "Max 1/hour".
- **Accept:** two runs 3 minutes apart both go through; the second of two quick clicks is refused with the remaining time in seconds; the card title matches whatever the env var says.

## D2 — Hermes Agent support

### D2.1 Read Hermes workspaces
- **Where:** `multi-user agent data`, `model / profile config`, `requirements.txt`.
- **Problem:** every reader hard-coded `~/.openclaw` paths, so a host running [Hermes Agent](https://github.com/NousResearch/hermes-agent) (which stores the equivalent data under `~/.hermes` in a different layout) rendered every agent panel empty.
- **Change:** `workspace_kind(user)` picks one layout per user — `~/.openclaw`, else `~/.hermes`, else nothing — and each reader dispatches to an `_openclaw_*` or `_hermes_*` branch that returns the *same* dict shapes. Hermes mappings: `cron/jobs.json` with ISO timestamps and a cron expression (description carries schedule + last run; the `prompt` is payload, not description); `memories/MEMORY.md` + `memories/USER.md` tagged by source instead of one file per day; no ISSUES.md equivalent, so those users contribute nothing; `config.yaml` as the `default` profile plus one per `profiles/<name>/config.yaml`, translated onto the openclaw profile keys so `_parse_profile` does the formatting (note the model id is `model.default`, not `model.model`). Adds `pyyaml`, imported behind a guard so a missed `pip install` costs only the Hermes model table.
- **Accept:** on a Hermes-only host `/api/agentdata` reports the user in `present`, lists its cron jobs, and shows `default` + one row per profile with the right provider/model/reasoning/fallbacks, issues empty; on an openclaw host every reader's output is unchanged (verified by diffing all five readers against the pre-change file); malformed or missing individual files are still skipped silently.

### D2.2 Hermes API key discovery (not done — deliberate)
- **Where:** `find_api_key`, and whatever reads `~/.hermes/auth.json`.
- **Problem:** `find_api_key` reads openclaw auth profiles only, so on a Hermes-only host the API test panel is visible (that server does have agents) but every probe answers `No API key configured for provider '<name>'`.
- **Change:** read `~/.hermes/auth.json` — schema differs from openclaw's `auth-profiles.json`, so confirm it against a real file first. Never log or render key material. Left out of D2.1 on the owner's instruction: mixing credential handling into that change would have muddied review.
- **Accept:** the API test finds a key on a Hermes-only host and reports latency, with no key material in any log, response, or panel.

## F2 — Alerts and fleet overview (owner request, 2026-12-08)

The dashboard only helps while someone is looking at it, and it shows one server at a time. F2 makes it tell you when something breaks and lets you see every server at once. It stays inside the existing model: the **hub pulls** from nodes on its own schedule. Telegram is an outbound notification to a person, not a push of metrics, so it doesn't conflict with "no push-based metrics". Delivery is Telegram (owner's choice), via raw `urllib` like everything else.

### F2.1 Machine-readable snapshot + cron fields
- **Where:** `get_sys_info`, `collector`, `get_cron_jobs`.
- **Problem:** the snapshot carries disk usage only as display text and CPU only as raw `/proc/stat` ticks, and cron jobs carry their next run only as a `LOCAL_TZ` display string formatted *on the node*. A hub in a different timezone can't parse that string correctly.
- **Change:** add `disk_percent` (in `get_sys_info`) and `cpu_percent` (in `collector`, once a delta exists) to the snapshot; add `next_ts` (epoch seconds, or `None`) to every cron job in `get_cron_jobs`, parsed from `next` with the node's own `LOCAL_TZ`. It goes in the shared wrapper, not in `_openclaw_cron` / `_hermes_cron`, so both readers stay byte-identical. All three fields are additive, so older hubs ignore them.
- **Accept:** `/api/snapshot` includes `disk_percent` and (after the second sample) `cpu_percent`; every `/api/agentdata` cron row has `next_ts` matching its `next` text; the readers' own output is unchanged.

### F2.2 Alerts with Telegram delivery
- **Where:** new `alerts` section after `data sources`; `init_db` (new `alerts` table); config at the top; `main` (start the thread in hub mode only).
- **Change:** a `fleet_watcher` daemon thread (hub only) polls every server every `DASHBOARD_FLEET_INTERVAL` s (default 30) through `source_snapshot`, plus `source_agentdata` every other tick, and evaluates these rules:
  - **down:** read fails for `DASHBOARD_ALERT_DOWN_AFTER` s (default 90)
  - **stale:** `sampled_at` hasn't advanced for that long (collector thread died). Compared against the hub's own clock, so node clock skew can't trigger it.
  - **disk:** `disk_percent ≥ DASHBOARD_ALERT_DISK` (90), fires immediately
  - **ram / cpu / loss:** `≥ DASHBOARD_ALERT_RAM` (90) / `_CPU` (95) / `_LOSS` (20), sustained for `DASHBOARD_ALERT_SUSTAIN` s (300)
  - **cron overdue:** an enabled job whose `next_ts` is more than `DASHBOARD_ALERT_CRON_GRACE` s (900) in the past. The scheduler didn't run it, which usually means the agent is down.

  A threshold of `0` disables that rule. Each alert is a row in `alerts` (`resolved IS NULL` while active), so a restart neither re-sends nor forgets open alerts. Telegram gets one message when an alert opens and one when it resolves. If the server is unreachable, its metric rules stay where they are (unknown ≠ fine). A server removed from the registry has its alerts closed silently. Resolved rows older than 30 days are pruned. Fields an old node doesn't send skip their rule instead of firing.
- **Telegram:** `DASHBOARD_TELEGRAM_TOKEN` + `DASHBOARD_TELEGRAM_CHAT_ID`, both optional; without them alerts are dashboard-only. The token is in the request path (Telegram's design), so it must **never** appear in a log, an error message, or the UI. Errors report the HTTP code and Telegram's `description` only.
- **UI:** an **Alerts** card at the top showing active alerts, the last few resolved ones, whether Telegram is configured, and a **Send test alert** button.
- **Accept:** stopping a node raises one "down" message after ~90 s and one "resolved" message when it returns; a restart of the hub while an alert is open sends nothing new; with Telegram unset everything still works and the card says so; `grep` of logs and UI shows no token.

### F2.3 Fleet overview grid
- **Where:** `main_page`; reads the watcher's `fleet` cache (guarded by `fleet_lock`).
- **Change:** when more than one server is registered, the top of the page shows a card per server: reachable or not, CPU / RAM / disk %, ping, agent-workspace count, and an active-alert badge. Clicking a card selects that server. The cache is filled through the `source_*` seam per server, so it never shows local numbers under a remote's name. Clients read the cache instead of each polling every node.
- **Accept:** with two servers registered and one of them stopped, the grid shows one green and one red card within a poll interval; clicking a card switches the page to that server; with only the local server the grid is hidden.

## Out of scope (decided — do not do)

- No test framework, no multi-file refactor, no Docker, no provider SDKs, no central metrics database. The deployment story stays "copy one file".
- TLS/HTTPS stays a reverse-proxy concern (documented in README), not in-app.
- No push-based metrics or message queues — the hub pulls from nodes on demand.
