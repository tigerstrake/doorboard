# Audit findings — open TODO / fix-later backlog

Provenance: two coordinator-led review rounds (2026-08-22 and 2026-08-23), verified
against code. Keep closed items for reference so they aren't re-done. Work the open
items down by priority, and prefer a superseding ADR over an improvised change where noted.

**2026-12-19 recheck** — Traced every open or partly done finding through the code
at `5cfbd22` and local git history. **FIXED** means fixed in git. Bare action tags
mean **STILL OPEN**. No live deploy, stolen-Pi drill or door test in this pass.

**Status legend:** `[ADR]` needs a superseding/new ADR or an owner decision before code;
`[FIX]` contained, code-fixable without a decision; `[DEPLOY]` lives in the installer /
systemd / host, sensitive on live hardware; `[DOC]` documentation only; `[DELETE]` remove
dead code/config.

---

## A. Security & privacy — need an ADR or an owner decision

- `[ADR]` **Automatic retention still deletes only *synced* media.** Door-media's
  age, per-kind size and total size passes all skip unsynced clips
  (`apps/door-media/.../service.py:1042–1115`). Explicit discard/admin deletion is
  separate (`:793–824,891–935`). Rows carry `session_id` and no `person_id` (`db.py:35–53`).
  On a long NAS outage, clips can sit indefinitely on the stealable SSD (§2) and new
  recording stops at `min_free_bytes` (`mediamtx_router.py:1079–1093`, `service.py:216–223`).
  Decide whether to accept the halt or supersede ADR-0007 with a loud, bounded exception
  to “never delete unverified”.
- `[PARTLY DONE a9a6fe5 · ADR-0043 §2]` **Enrollment invite secret.** Door-visiond
  `service.py:887–894` puts the secret in `#s=…` and registers only its hash. The phone
  still sends the raw `X-Doorboard-Invite-Secret` on **both lookup and submit**
  (`apps/public-relay/app/e/[token]/EnrollFlow.tsx:135–149,338–362`). The relay hashes
  it there (`lib/handlers/enrollInvite.ts:25–33`, `enrollSubmit.ts:47–50`). That's out of
  the request line, but a compromised relay still learns it before use. E-11 needs
  the deferred hash-only check on both calls, the raw secret only inside the sealed
  manifest, its own ADR and a phone-to-door test.
- `[PARTLY DONE 0a19ced · ADR-0047]` **Who can mint a DoorPad invite?** The loopback
  default (door-api `__main__.py:14`) and `deploy/pi-door/Caddyfile:26–38,84–87` keep
  `/doorpad/enroll-invite` off the LAN. The kiosk still calls it unauthenticated
  (`app.py:2157–2175`). Visiond checks lock, privacy and caps (`service.py:843–857`,
  `settings.py:162–165`, default 6/hour, 0 disables). Decide whether standing at a
  shared dorm door is enough authorization under ADR-0019.
- `[PARTLY DONE 0a19ced · ADR-0047]` **Recognized identity on `/ws` and `/session`.**
  Neither route is on the proxy allow-list. Locally both still give out the kiosk
  snapshot without auth (door-api `app.py:304–331,1782–1784,2738–2742`,
  `session.py:121–130`, `broadcast.py:85–93`). Only guestbook creation is withheld
  from the social feed (`app.py:280–296`). `social.checkin_created` still sends
  `person_id` and `photo_recording_id` (`social/service.py:456–465`). The public/owner
  split is still owed. Review ADR-0044's LAN exception for a dorm too. The proxy
  allows `GET /visitor-token`, which can even start a touch session, and then
  `/visitor-session`, which returns `attributed_to` when consent covers attribution
  (`deploy/pi-door/Caddyfile:35`, `app.py:1051–1064,1111–1165,2152–2154,2223–2233`).
- `[FIXED 0a19ced · ADR-0047]` **Kiosk Vite dev server on `0.0.0.0`.**
  `deploy/pi-door/install-home-layout:187–193,229` serves `dist` on `127.0.0.1:5173`
  and enables the allow-listed proxy. `apps/door-ui/vite.config.ts:9–26` has lost
  the `/door-media` proxy too. Check actual binds and old env overrides on the Pi.
- `[FIXED 9d2ebfb]` **Root timer jobs ran user-writable scripts.** Both installers
  (`deploy/pi-door/install-home-layout:212–216`, `install-systemd:57–59`) install
  root-owned copies under `/usr/local/lib/doorboard/`. The home installer removes
  both old drop-ins. `infra/systemd/doorboard-health-agent.service:10` and
  `doorboard-enrollment-unlock.service:25` run the copies. Verify live units on deploy.
- `[ADR]` **Two MediaMTX owners still configured.** `deploy/pi-door/install-home-layout:195–198,222`
  points the standalone unit at the same SSD config as door-media. `install-systemd:85`
  also enables it and `infra/systemd/door-media.service:4–5` pulls it in. Door-media
  only knows mock or managed (`settings.py:92–95,365–372`, `app.py:85–92`) and spawns
  its own process (`mediamtx_router.py:394–399,417–449`). Both can contend for
  9997/8554/8889. Stream readiness can't say which one won. Pick one owner (door-media
  per ARCHITECTURE §3) and check process ownership and playback on the Pi.
- ~~`[ADR/FIX]` **The personalized-greeting light has never run on hardware.**~~ **FIXED
  2026-08-23 (ADR-0040):** door-api owns the single ESP32 UART, so door-visiond now relays
  `door.profile_update`/`clear` to door-api's new `/internal/esp32/profile` route and door-api
  puts them on the wire (throttled ~1 Hz on the relay path, immediate on a changed profile).
  This also removed the latent cross-service seq-counter hazard. See "Already FIXED".
- `[DEPLOY]` **The door plane still defaults to cleartext on the LAN.**
  `deploy/pi-door/Caddyfile:14–21,40–52` allows just two admin media pulls, both
  with the admin bearer over HTTP when enabled (`.env.example:159–161`, control-plane
  `telegram.py:207–213,240–246`). That bearer can read video messages and bell
  thumbnails (door-api `app.py:2256–2271,2287–2305`). The examples also send the ingest
  bearer and fetch the LUKS key over HTTP (door-sync `targets.py:199–212`, `.env.example:100`,
  `deploy/pi-door/enrollment-unlock.env.example:12`). NUC HTTPS covers `/status/*`
  (`6b14308`, `infra/caddy/Caddyfile:14–23`) but is optional. Mosquitto still exposes
  plain 1883 on all interfaces by default (`infra/compose/docker-compose.yml:51–55`,
  `mosquitto/mosquitto.conf:13–18`). The Pi bridge is opt-in. Verify TLS, bind
  addresses and segmentation on the real dorm network.
- `[ADR]` **A stolen Pi can still self-unlock within reach of the NUC.**
  `scripts/doorboard-enrollment-unlock:33–37,48–87` fetches the key at boot.
  `infra/systemd/doorboard-enrollment-unlock.timer:5–16` retries failures every
  120 s and stops after success. The NUC logs the peer and limits failed auth,
  but possession of `CONTROL_PLANE_ENROLLMENT_KEY_TOKEN` still suffices
  (control-plane `app.py:205–229,290–301`). A neighbor in the dorm can stay on the
  same Wi-Fi. Decide on manual or presence-gated release and drill token rotation.
- `[PARTLY DONE e13b6db · 3db4dc7 · 5035995 · f00e0f9]` **Purge chain gaps.**
  **The NUC leg exists.** Visiond queues before deleting locally (`45d71f2`,
  `service.py:515–558,790–814`). Door-sync accepts the purge (`app.py:280–286`),
  queues it (`engine.py:184–195,210–213`) and sends `DELETE /people/{person_id}/events`
  (`bad4ae7`, `targets.py:224–232`). The NUC calls `purge_person` (`app.py:801–815`).
  Check delivery with the deployed tokens. **Still open** —
  - Door-api's authenticated `/internal/purge/{person_id}` **exists** (`e13b6db`,
    `app.py:1882–1898`). `social/store.py:294–318` hard-deletes attributed guestbook
    entries, votes and check-ins. Nothing calls it on unenroll. Add a durable second
    delivery. Clearing a cached name on an admin expiry (`5035995`, `app.py:641–652`,
    `session.py:332–366`) only clears the live session and its saved copy.
  - The NUC deletes matching events and scrubs social text/labels by `person_id`
    (`3db4dc7`, `purge.py:30–76`). The mirror keeps the ID. `session.state_changed`
    archives `display_name` without that key (door-api `session.py:476–496`).
    Guestbook events also omit the key (`social/service.py:279–287`, control-plane
    `projections.py:190–207`). A person purge misses those copies. Ingest doesn't
    check the purge tombstone before inserting late events (`ingest.py:51–52,107–131`).
  - **Individual deletion** now scrubs the NUC mirror and raw event when present
    (`f00e0f9`, `deletion.py:54–86`). Door-api still soft-deletes guestbook/check-ins
    (`social/store.py:274–292,513–528`), retaining text/labels. No individual vote
    delete (`social/service.py:48–51,534–579`). Neither entry deletion nor person
    purge follows attached photos through the separate gallery delete (`app.py:2560–2595`).
  - Door-voice forgets only the cooldown (`app.py:71–77`, `policy.py:102–104`).
    `VOICE_GREETING_ALLOW` remains env config (`settings.py:30,86–89`) outside every
    deletion path.
- `[PARTLY DONE 82b2c57 · 0a19ced]` **Privacy mode / recognition camera.**
  Visiond stops fetching frames for recognition (`service.py:1143–1165`,
  `pipeline.py:561–584,622–626`). Only dual-camera mode uses the dedicated reader
  (`settings.py:224–234`). The proxy excludes snapshots, but door-media has no
  privacy gate on loopback `/snapshot/recognition` (`app.py:527–543`). Another local
  poller can keep that reader running or restart it after idle (`mediamtx_router.py:993–1005`,
  `frame_reader.py:76–85,126–133,176–186`). Keep the visitor stream working per ADR-0009
  E-6. Visiond's `event_forwarder.py:47–49,184–187` skips `vision.privacy_mode_changed`
  even though door-api handles it (`app.py:653–663`). The DoorPad notice is static
  (`App.tsx:4275–4279`, `packages/ui-kit/src/CameraNotice.tsx:19–31`). Still need
  live state and a check of the actual sensor on the door.
- `[PARTLY DONE 30ffa51 · 47083e1]` **Biometric log redaction.** The filter scrubs
  `record.msg` (`packages/observability/.../redaction.py:151–176`). Visiond installs
  it on stdout (`__main__.py:22–34`), and both `matcher.py:25` and `hailo_pipeline.py:33`
  use `get_logger`. **Still open** — `logging_json.py:98–127` defaults to no filters.
  Door-media, door-api, door-sync and control-plane-api still take that default
  (their `__main__.py` lines 23, 22, 21 and 20 respectively). ADR-0009 E-4 keeps
  vectors out of events, but door-media handles frames. Cover it first.
- `[DONE 716d749]` **Raw enrollment photos written to the SSD for no functional reason**
  (`door-visiond .../service.py`: `img_path.write_bytes(image)` then `read_bytes()` when the
  embedder already takes bytes). The `finally` wipe is `rmtree` (unlink, not overwrite). Fixed:
  embed straight from memory — no plaintext image ever at rest; `_wipe_enroll_tmp` still clears
  the tmp root at startup. Tests updated.
- `[PARTLY DONE 6b79c3b · a3b3fc1]` **Relay invariants / stolen-Pi drill.**
  `ARCHITECTURE.md:145` now documents the name inside the sealed enrollment manifest
  (`EnrollFlow.tsx:338–362`). ADR-0044's visitor projection sends `attributed: bool`
  (door-api `app.py:1235–1251`, relay `lib/validate.ts:233–266`).
  `docs/adr/0017-public-visitor-relay.md:61–66` still describes `attributed_to` as a name.
  Cross-reference the amendment and qualify the E-11 claim in
  `docs/runbooks/security-checklist.md:86` given the raw invite header above.
  The September re-audit was code/config only (`:3–7,90–100`). Walk the actual
  network, inventory the stolen Pi's residual data, time revocation and date the checks.

## B. Correctness & reliability — contained, fixable

- `[DONE 417b5ab]` **door-media 422 permanently wedges door-api's media outbox.** Strict FIFO
  (`persistence.py` `ORDER BY rowid LIMIT 1`), no attempt cap, no dead-letter, no
  skip-past-poison-head. One contract-drift 422 on a partial deploy blocks all bell-clip
  recording forwarding until the outbox fills and evicts the head. Same shape for the sync
  outbox. Fixed: `dead` column + `WHERE dead = 0` head select + `max_attempts` cap on both
  outboxes (mirrors door-sync's queue); dead count on /metrics + degraded /health. Tests
  prove the wedge is gone. Needs redeploy to the Pi.
- `[DONE 1609ef3]` **door-sync SSE consumer catches the wrong exception** (`sources.py`: `except
  (JSONDecodeError, KeyError)`, but `parse_event` raises `ValidationError`), so one
  schema-invalid media event tears down the whole clip-sync stream and mislogs it as a
  disconnect. Fixed: `_handle_frame` swallows any per-frame error; only a transport failure
  reconnects. Tests pin it with a real `parse_event` ValidationError. Needs redeploy to the Pi.
- `[DONE 1609ef3]` **LED profile catalog drift (VERIFIED drift today).** `PROFILE_CATALOG` had
  `warm_amber, violet_dusk, coral_glow, cool_white`, none of which exist in the firmware's
  `door_effect_from_name` — so 4 of 6 enrollable profiles silently fell back to `blue_wave`.
  Fixed: reconciled all four profile surfaces (door-visiond, ui-kit, phone EnrollFlow, admin
  dropdown) to the firmware's six effects; new test parses the firmware source so it can't
  drift again. Needs redeploy to the Pi + phone relay.
- `[DONE 8d8f8f8]` **`INFERRED_SOURCES` is dead code** (imported nowhere); the real `tracking_enabled`
  consent gate is three inline literals in `presence_engine.py`. A new inferred presence
  source would bypass the gate silently. Fixed: wired `INFERRED_SOURCES` as the single gate in
  `_build_entries`; invariant guard test pins the set complete. NUC-only change (redeploy control-plane).
- `[PARTLY DONE 5b77edd · 4c62937]` **Finalize can still orphan a clip on restart.**
  Door-media uses `synchronous=FULL` (`db.py:146`). Startup now deletes old `path IS NULL`
  rows (`service.py:145–155`, `db.py:292–305`). But a crash after the MP4 rename and before
  `update_finalized` loses the in-memory result (`service.py:375–425`). Nothing matches
  final files back to rows, and door-sync skips rows missing a path or checksum
  (`engine.py:380–385`). Reconcile those files before sweeping the rows.
- `[PARTLY DONE 55fce2e · 6e82276]` **Clip atomicity / temp files.** Door-media writes
  both video-only concat and the audio mux to sibling files, then renames them into
  place (`mediamtx_router.py:887,1297–1338`). Startup prunes `.concat_*`, `.muxed_*`
  and `*.m4a` (`service.py:74–95,145–149`). **Still open** — no explicit `fsync` on
  the clip or its parent directory. SQLite's FULL setting covers the DB only.
- `[DONE 2515b5d]` **door-sync reconcile never re-runs after an SSE reconnect** (`sources.py`
  called it once at lifespan; door-media `/events` has no replay), so finalized events emitted
  during a door-media restart were lost. Fixed: reconcile runs on each reconnect (`_on_connected`
  hook); idempotent, failure-swallowing. Tests pin it.
- `[PARTLY DONE e5bcfcf · 6e82276 · c676ac6 · a3a13a0]` **Health/metrics gaps.**
  `infra/monitoring/alert.rules.yml:54–86` has MediaStreamDown, SyncDeadLetter and
  OutboxDeadLetter. Door-media counts failed cuts (`door_media_finalize_failures_total`)
  and reports active windows, segment bytes, snapshot cache stats and reader restarts
  (`app.py:274–279,297–355`). Empty output fails the cut but has no separate counter. Frame
  counts exist internally. Stream `ready` alone can't detect black/frozen frames
  (`mediamtx_router.py:309–323,717–719,1136–1151`). Expose frame progress/quality and
  zero-byte metrics and check them on the door. A stale backup only fails the Compose
  healthcheck (`infra/compose/docker-compose.yml:170–179`). Still no backup-failure alert.
- `[DONE 7c6b2d3]` **Postgres restore is not error-checked** — neither the runbook nor the
  integration test passed `psql -v ON_ERROR_STOP=1`, so a partial restore reported success.
  Fixed in both, plus `set -o pipefail` on the `gunzip | psql` pipelines. New integration test
  injects one bad statement ahead of a valid dump and asserts psql exits 3 and applied nothing
  after it; verified against a real Postgres 16.14 that it fails without the flag.
- `[FIXED 059497b · d619610 · a58c60d · 329da0b]` **Perf harness measured only a
  conversion.** `tests/performance/harness.py:181–221,292–344` now times the button
  queue → real session machine → `VISITOR_MODE` on `/ws` and, separately, the door-media
  POST through recording start. Both use on-disk SQLite. The gate checks the p95
  budget and `max(3 × baseline, 2% of budget)` and names five paths as N/A
  (`packages/observability/.../harness_core.py:52–63,232–274`). Physical latency
  still needs the rig (`harness.py:398–411` is a stub).
- `[FIX]` **No startup cross-checks for twin registries.** Still open. LED profiles
  (door-visiond `enrollment.py:47`), the DoorPad effect (door-api `config.py:418`,
  `app.py:934`) and inferred sources vs precedence (control-plane `presence.py:40–59`)
  have tests, but no startup comparison. `packages/contracts/.../events.py:856–956`
  checks each type literal, never `EVENT_MODELS` against the separate `DoorboardEvent`
  union. Drift can still silently lose an effect, skip a consent gate or split the catalog.
- `[PARTLY DONE 6e82276 · c676ac6]` **Leaked windows pin segment age retention.**
  Failed cuts release their windows (door-media `service.py:390–407`,
  `mediamtx_router.py:668–681`). A byte cap now overrides the age clamp
  (`:492–512,1217–1245`). **Still open** — no reaper for a window that never reaches
  finalize. `app.py:659–665,691–714` starts a bell clip but skips bell finalization on
  `visitor:discard`, `timeout:review` and `timeout:inactivity`, discarding only video
  messages. Answered/unanswered normally closes the bell earlier. A stranded
  `BUTTON_PRESSED` can go straight to inactivity end (door-api `session.py:1008–1028`,
  `packages/contracts/.../events.py:154–157`). Eight stuck windows at the default cap
  block new recordings (door-media `service.py:209–214`, `settings.py:343–347`).

## C. ESP32 firmware (`firmware/esp32-door-controller`) — `main.c` builds in CI

- `[PARTLY DONE fd7d3a6]` **CI coverage of `main.c`.** `.github/workflows/ci.yml:182–206`
  runs the ESP-IDF 5.3.2 device build on `firmware/**` changes (`main/CMakeLists.txt:2`).
  **Still open** — the host tests in `tests/firmware/` exercise the button, protocol
  and effects components. Nothing runs `main.c`'s ISR, tasks, queues or watchdog setup in CI.
- `[FIXED 1cbecf6 · c6e1755]` **Constant `boot_id` / bells lost after reboot.**
  `main/main.c:695–698` seeds each boot from `esp_random`. Door-api overrides the transport's
  `door-pi` default with a fresh UUID per link (`esp32_link.py:112–125`).
  `packages/esp32-link/.../esp32.py:260,612–624` resets inbound dedupe on a new `hello`.
- `[FIXED 693cdde]` **49.7-day tick rollover.** The ISR and `mono_ms()` now both take
  64-bit milliseconds from `esp_timer_get_time()` (`main/main.c:69–88,193–212`).
- `[FIXED 5f07fb6]` **Missing partial-frame timeout / bare key search.**
  `components/door_protocol/door_protocol.c:37–58,472–492,647–656` drops a stale
  prefix before the next `profile_clear` after 1 s of silence or on starting `hello`.
  `find_key` checks member boundaries and the colon so a string value can't mask the key.
  The host cases cover both (`tests/firmware/wire_protocol_conformance.c:591–629,681–701`).
- `[FIXED 5f07fb6]` **Oversize-line truncation.** `door_protocol.c:472–532` counts
  `rx_errors` and discards through newline or the silence timeout before parsing again.
- `[FIXED 5f07fb6]` **Boot-only `hello`.** `door_protocol.c:318–333,647–685` queues a fresh
  `hello` with `boot_id` and `fw_version` on a new Pi handshake and on entry to fallback.
- `[PARTLY DONE 5f07fb6 · 980dc5d]` **Silent TX loss on a Pi outage.** A full queue
  increments `tx_dropped`, sent in the heartbeat (`door_protocol.c:259–261,843–865`)
  and exposed by the Pi (`esp32.py:491,645–651`, door-api `app.py:1772–1774`).
  **Still open** — only the queue head transmits. Running out of retries removes
  it without counting the loss
  (`door_protocol.c:791–816`), so a lost press can still go unreported.
  - `[FIXED 5f07fb6]` **Watchdog.** `main/main.c:654–676` calls `esp_task_wdt_reconfigure`,
    falls back to init only on `ESP_ERR_INVALID_STATE` and checks the result.
  - `[FIXED 5f07fb6]` **Fallback.** The cue still lasts 600 ms, but the state survives
    it. It plays on entry and again on presses without a live profile
    (`main/main.c:202–220,520–527`, `door_protocol.c:676–705`).
  - `[NO LONGER APPLIES · 5f07fb6]` **Knock detection as a current responsibility.**
    `ARCHITECTURE.md:73` now calls it planned. `main/Kconfig.projbuild:3–8` defaults off
    and `main/main.c:554–566` is still a stub. Don't count it as a working sensor.
- `[FIXED 5f07fb6]` **Parsing and FreeRTOS queue calls with interrupts disabled.**
  `main/main.c:415–469` copies the line, parses outside the lock, applies under the lock
  and enqueues effects after releasing it.
- `[PARTLY DONE c6e1755 · e9bdc70]` **Pi-side serial spin / second sequence counter.**
  `packages/esp32-link/.../esp32.py:739–753,880–906` bounds writes and waits for the tty
  to become writable. Production goes through door-api's `send_event` (`app.py:1033`).
  **Still open** — visiond's injected transport path allocates its own `_esp32_seq`
  (`apps/door-visiond/.../service.py:1266–1274,1308–1333`). Use the transport's
  sequence there too.

## D. Operability / cost

- `[PARTLY DONE — gate DECLINED, see ADR-0045]` **Aircraft polling.** Off by default.
  When enabled, `auto` without OpenSky credentials picks adsb.fi at 30 s (~86k polls/mo,
  wallboard-worker `settings.py:62,140–151`, `scheduler.py:256–275,348–356`). A visibility
  gate still has no useful signal — the kiosk and door-voice stay connected even with
  the screen off. The ambient grid renders all tiles at once and there's no visibility
  signal from the Pi to the NUC. The owner can change `WALLBOARD_AIRCRAFT_INTERVAL_S`.
  **Backoff is only partial.** Exceptions and timeouts back off to 30 min (`e99b969`,
  `687e36d`, `scheduler.py:147–189`). But adsb.fi failures serve cache or raise
  `AircraftDataUnavailable` (`integrations/aircraft/src/aircraft/provider.py:359–383,433–439`).
  `jobs.py:310–321,365–378` publishes cached data or returns `None`. Both count as success.
  A sustained outage can still poll at full rate. Distinguish a failed fetch from a
  successful empty sky.
- `[DONE e99b969]` **wallboard-worker scheduler fires every job immediately on each (re)start**
  (boot burst) and has **no job-level backoff**. Fixed: jobs start staggered
  (`WALLBOARD_SCHEDULER_STAGGER_S`, 2s each) and a job that raises has its next run doubled to
  a 30 min cap (`WALLBOARD_SCHEDULER_BACKOFF_MAX_S`), resetting on the first success. Backs off
  on an exception only — a job returning None is stating it has nothing to publish. Both
  settings passed through compose (test_env_example_compose_safety caught their absence).
- `[ADR]` **NAS archive and NUC `events` still grow without a retention policy.**
  Door-sync uploads verified clips (`targets.py:120–158`). Explicit photo deletion
  unlinks files but keeps manifest tombstones (`gallery.py:148–150,181–219,244–252`).
  `engine.py:441–457` prunes the completed queue only. On the NUC, `events.person_id`
  is nullable and indexed, with no cascading FK (control-plane `models.py:45–61`).
  `purge.py:30–34` only deletes events matching a person. Agree limits with the owner
  (`deploy/nas/README.md:8` — indefinite violates the handoff), then add prune jobs.
- `[FIX]` **Pi clock steps can still break token TTLs and retries.** Door-api mints,
  caches and checks visitor expiry against wall time (`app.py:1079–1090`,
  `visitor_tokens.py:55–57`). Both media and sync outboxes use epochs for due times
  and retry windows (`app.py:809,866–877,902`, `persistence.py:297–317,375–387,458–478`),
  as does visiond for purge retries (`purge_outbox.py:34–49,62–64`). A forward step can
  expire a fresh token or dead-letter a fresh event on its next failure. A backward
  step can stall delivery. Door-sync's startup clamp (`41f3e42`, `engine.py:404–419,449`)
  covers only its own queue. Keep UTC on the wire, bound local durations monotonically
  and rebase retries on restart. The installer only orders services after `time-sync.target`
  (`deploy/pi-door/install-home-layout:134–146`). Check the Pi's pre-NTP clock on cold boot.
- `[DONE 8c88deb]` **door-voice WS reconnect has no backoff** (flat 3s). Fixed: doubles 3s → 30s
  (`VOICE_RECONNECT_MAX_DELAY_S`), resetting when the subscription is accepted rather than on a
  clean exit, so a long-lived stream that drops reconnects promptly.

## E. Docs / hygiene

- `[DECIDED 2026-09-10 — owner-only, ADR-0018 stands]` **Task #19's wallboard request
  no longer applies.** The owner kept both streaks and frequent-visitor counts off
  the public wallboard (`5725b9a`, ADR-0018 §3/E-24, “never arrival history, never
  counts”). The public ranking defaults off (door-api `social/routes.py:243–253,414–421`,
  `.env.example:30`). The admin collage returns both (`93f0bdb`, `social/service.py:489–507`,
  `app.py:2695–2712`). Small correction — `/reveal` shows the ranking but hides the
  only streak panel (`RevealPage.tsx:41–51,109–114,130–138`, `wallboardChannels.tsx:108–116,175`).
  No wallboard tile by decision. Reopening it needs the superseding ADR first.

- `[PARTLY DONE]` **Runbook, events and failed admin auth.**
  - `[FIXED 65c4cf7]` **Storage SQL and log keys.** `docs/runbooks/storage-full.md:62–65,88,95–97`
    now matches door-media `db.py:35–53`, `service.py:685,942,982–990` and
    `mediamtx_router.py:519`. Both queries checked against that schema in memory.
    **Still open** — the Pi walkthrough (`storage-full.md:3–5`). Correct the 30 s status
    claim (`:22–24`). Both the status and retention loops wait 60 s by default
    (`settings.py:360–363`, `service.py:982–986,1006–1018,1121–1136`). Scenario B
    (`storage-full.md:77–85`) needs the repo's `.env` re-rendered for systemd
    (`deploy/pi-door/install-home-layout:38,122–125,164–172`). Editing the SSD's `.env`
    won't do it, and restarting doesn't force an immediate prune.
  - `[FIXED 80dd218]` **Aircraft fields.** `docs/protocols/events.md:127` now lists all
    14 optional fields on `ambient.aircraft_summary.nearby[]` (ADR-0015,
    `packages/contracts/.../events.py:549–586`, wallboard-worker `jobs.py:342–362,376–394`).
  - `[PARTLY DONE 0e8768a]` **Failed admin auth.** The NUC logs and counts missing and
    invalid admin and enrollment-key bearers (control-plane `app.py:159–199,220–225`).
    The Pi still just rejects them — door-api `app.py:1634–1646` and `social/routes.py:284–303`,
    door-media `app.py:159–177`, door-sync `app.py:140–150` and visiond `app.py:111–125`.
    Log failed admin checks there too, without logging credentials.
- `[DONE — but the finding was wrong on 2 of 3]` **Dead config.** (`SYNC_UPLOAD_TOKEN`
  dead-alias was **FIXED**.) Verified each claim before acting:
  - `DOORBOARD_ENV` — genuinely read by nothing. **Removed** from
    `deploy/pi-door/doorboard.env.example` and the pi-replacement runbook step.
  - `HOME_ASSISTANT_URL` / `HOME_ASSISTANT_TOKEN` — **do not delete.** They are not in
    `.env.example` at all. The two references are deliberate: the HA integration README
    documents them as *Home Assistant-side* config, and `door-sync/tests/test_credential_fence.py`
    lists them in its **denylist** — the T-502 guard that greps door-sync's source to prove
    high-trust credentials never land on the stealable Pi (ARCHITECTURE.md §2). Deleting them
    would silently widen a trust boundary while looking like tidying.
  - `RetentionConfig.min_free_bytes` — unread, but not a bug. `Settings.retention` populates it
    from door-media's own `min_free_bytes`, which is what enforcement actually reads at each
    storage check, so the two cannot diverge. Left in the schema with a comment saying where
    enforcement really lives, rather than churning a shared model.
- `[DONE]` **`_frequency_stat_is_enabled()` off by default is correct, but enabling it makes the
  public shape identical to admin** (publishes `person_id` + ranking). Fixed: `_stat_to_public_dict`
  (label + count) / `_stat_to_admin_dict` (adds `person_id`), mirroring the existing
  `_guestbook_to_public_dict` / `_admin_dict` pair. **The finding understated it** — `person_id`
  was also on public `POST /checkins` and `GET /checkins` via `_checkin_to_dict`, i.e. leaking
  regardless of the flag, and `GET /checkins` is paginated, so the ranking was reconstructible by
  hand with the feature switched off. Public check-ins now carry `is_recognized: bool` instead.
  P-31's "flag both on and off" clause is now actually exercised (it was parametrised on nothing
  and `person_id` was not in its leak list).
- `[ADR]` **`photo_recording_id` is still on public `GET /checkins`.** Create and the
  unauthenticated list share a serializer (door-api `social/routes.py:181–203,388–412`).
  `tests/test_social_api.py:283–298` pins that round-trip. ADR-0013 §1 specifies the
  request, storage and event. It doesn't explicitly require public listing. The proxy
  excludes `/checkins` (`deploy/pi-door/Caddyfile:35`), but the local list still reveals
  which check-ins reference a photo before owner approval (§2). Decide whether to
  mirror ADR-0033's public guestbook omission (`social/routes.py:135–161`).

---

## Pending deploy (packed for transport 2026-08-23 — live status unverified)

- `[DEPLOY]` **Check the installed revisions and config, NUC then Pi** (ADR-0041,
  `deploy/nuc/README.md`, `docs/runbooks/pi-replacement.md`). The August changes
  (`e9bdc70`, `10ad701`, `8dd3eda`) are in git. Check the real binds, proxy and root
  jobs in §A. Presence now re-publishes on MQTT (re)connect (`f77ee47`, control-plane
  `state.py:185–213`). Check resident names against actual subjects — door-ui pairs
  `VITE_RESIDENTS` by position (`App.tsx:1860–1865,1890–1895`).
  - **Recheck the owner's face and re-enroll if needed.** The July-20 templates'
    reported ~0.33 was below the default 0.62 (visiond `settings.py:61`, `matcher.py:93–115`).
    Can't confirm today's templates, score or cause from git. Test the greeting light
    end to end (visiond `service.py:414–434` → door-api `app.py:1029–1039,1848–1879`).
  - **DoorPad admin unlock** (ADR-0042) still reaches the token gate by long press or
    the recognized-name button (`App.tsx:1245–1248,2853–2883,3818`). Check sign-out on
    the shared pad. It remembers the bearer in `localStorage` until explicit sign-out
    (`:569–571,3782–3796,3876`). Couldn't find an inactivity lock.
- `[DEPLOY]` **Verify on-device after deploy.** Record, stop and preview a video message.
  Try Send and Discard on separate messages. Door-media finalizes on review and checks
  the playback token (`app.py:485–524,681–689`). Door-api needs a row with a path
  (`app.py:2033–2076,2817–2832`).
  The client tries up to 60 fetches with 500 ms between them and no timeout per fetch.
  The screen says you can send now, but `mediaActionPending` disables Send and Discard
  during that wait (`App.tsx:2292–2330,3220–3267`). The two MediaMTX owners in §A are a possible
  cause of “preparing playback”. No live trace confirms it.
  Check both displays too — camera notice on the DoorPad only, About off the ambient
  grid (`App.tsx:2254–2263,4274–4281`), bell layout, guestbook and About readability,
  hidden scrollbars (`App.css:301–313,593–617,3383–3431,3758–3781`), moving satellites
  and hidden seam (`wallboard/SatelliteGlobePanel.tsx:143–173`, `globe.ts:136–154`),
  flight zoom and type icons (`AircraftFocusPanel.tsx:182–210`).

## Already FIXED (do not redo) — 2026-08-22 / 2026-08-23

pg-backup false-success + eviction; NAS mount-marker for clips **and** gallery; honest
health for door-media (`ready`) and door-sync (oldest-pending age); doorpad effect delivery
(transport `make_message` seq + `generic_press`); matcher `best_person_id` biometric-log
leak; door-voice's 42 tests wired into CI; stale presence test; events.md re-sync; Grafana
loopback + required password; 10 config/doc mismatches (TZ→wallboard-worker,
`SYNC_INGEST_TOKEN`, aircraft-observer coords, ESP32 `.env` staleness + device, VOICE/MQTT Pi
keys); guestbook unmoderated-broadcast leak; relay attribution session-binding (can't name
the wrong person); four door-ui UX fixes (honest ring, wallboard staleness watchdog + dot,
camera/privacy notice, boot-clock guard).
