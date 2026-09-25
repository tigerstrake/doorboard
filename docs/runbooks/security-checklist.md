# Deployment security checklist (T-701)

**Reviewer:** Claude tier · **Date:** 2026-07-08 (code/config review at `main`, post-M6) · **Re-audited:** 2026-09-24 against the deploy/infra audit — the deploy walk on the real network is still pending · **Scope:** whole system
**Basis:** handoff §16 (security requirements), §3.2 (physical security), §5 (trust boundaries); ARCHITECTURE.md §2 (trust model); ADR-0007 (storage tiers), ADR-0009 (deletion + encrypted enrollment), ADR-0043 (relay on Cloudflare), ADR-0047 (one LAN listener on the Pi).
**Verified-on:** code/config only — no line below has yet been dated ✅ against the live network or hardware.

**Verdict:** ✅ **No blocking findings at the code/config level** as of the 2026-07-08 review — T-790 was not gated on security grounds. The 2026-09 audits then found three deploy-level items the July review had marked ☐ rather than checked: the live installer served the kiosk from a Vite dev server on `0.0.0.0` (the whole checkout readable from the corridor), root ran user-writable scripts every 30 s, and the door plane has no TLS. The first two are closed in the repo (ADR-0047 proxy; root-owned copies under `/usr/local/lib/doorboard/`) and need the deploy walk to be dated; the third is open in `docs/audit-findings-todo.md`. Remaining items are network/physical controls that can only be verified against real hardware at deployment time (marked ⏸); they are tracked, not resolved.

Legend: ✅ verified in code/config now · ☐ verify at deployment (network/host) · ⏸ deferred — requires physical hardware.

## §16 security requirements

| # | Requirement | Status | Evidence / action |
|---|---|---|---|
| 1 | Public and admin routes separated | ✅ | `control-plane-api` `_require_admin` gates all `/admin/*` via `secrets.compare_digest(presented, cfg.admin_token)`; door-api visitor routes are token-scoped, admin routes separate + authenticated. |
| 2 | Don't expose raw MediaMTX / RTSP / SSH / Hailo broadly | ☐ | Every door service binds `127.0.0.1`; the only LAN listener is `door-proxy` on `:80` with an allow-list (ADR-0047, `tests/test_pi_proxy_allowlist.py`); MediaMTX consumed locally via WebRTC. **At deployment:** confirm `ss -ltn` on the Pi shows only `:80` and `:22` on non-loopback; firewall to the door VLAN; no port-forwards; SSH key-only, LAN-scoped. |
| 3 | No direct public-internet exposure | ☐ | No service opens an inbound public listener in code. **At deployment:** confirm the router has no port-forwards to Pi/NUC; outbound-only for ambient adapters. |
| 4 | VLAN / firewall segmentation | ☐ | **At deployment:** put the door plane on its own VLAN; allow only Pi→NUC (control-plane + sync) and Pi→NAS (scoped upload); deny door-plane→WAN except the known ambient egress (below). |
| 5 | Device-specific credentials | ✅ | `control-plane-api` issues **scoped** service tokens (`ingest` / `config` / Pi-scoped) via `POST /admin/tokens`; the Pi holds only its scoped set, never the admin token. |
| 6 | No secrets in git | ✅ | Working tree + full history scanned: zero `.env` / `.pem` / `.key` / credential files ever committed; no high-entropy secret assignments in source. CI enforces the file check on every PR. |
| 7 | `.env.example` only | ✅ | `.env.example` present; `.env` is git-ignored. |
| 8 | Rotate tokens | ✅ | `POST /admin/tokens` (issue) + `DELETE /admin/tokens/{id}` (revoke) + list; procedure in [token-rotation.md](token-rotation.md). |
| 9 | Tokenized / rate-limited QR endpoints | ✅ | Visitor URLs carry HMAC-signed, short-lived tokens (`hmac` + `compare_digest`); social writes rate-limited (5 / 60 s default) via `social/ratelimit.py`. |
| 10 | Sanitize user-generated content | ✅ | `social/sanitize.py` + rejection paths in `social/service.py`; invalid/oversized/injection inputs rejected (rejection counters emitted). |
| 11 | Prevent wallboard untrusted HTML | ✅ | No `dangerouslySetInnerHTML` / `innerHTML` with user data anywhere in `door-ui`/`ui-kit`; `SocialRenderers.tsx` builds text nodes; `social.test.tsx` asserts `<script>` payloads do not execute. |
| 12 | Deployment security checklist | ✅ | This document. |

## Trust-boundary confirmations (ARCHITECTURE.md §2)

- ✅ **No admin credentials or long-term archive on the door Pi** — Pi holds only scoped tokens; archive lives on NAS (ADR-0007). Verified: no door-Pi service imports admin secrets or ambient-integration credentials. Listed so it is checked rather than re-derived: the one root-held credential on the Pi is `/etc/doorboard/enrollment-key.token` (root, 0600) — the **narrow** LUKS release token, not the passphrase, which never leaves the NUC (ADR-0009 §6). It unlocks nothing but the key-release route, and rotating it is one line on each side.
- ☐ **Who holds the NUC admin token** (`CONTROL_PLANE_ADMIN_TOKEN`): control-plane-api itself; the Home Assistant container (`CONTROL_PLANE_ADMIN_TOKEN_HEADER`, for the presence `rest_commands`); the Alertmanager container (`/admin/alerts` webhook); and the owner's browser for the admin UI. Nothing on the Pi. **At deployment:** confirm those four and no others (`docker compose config | grep -n ADMIN_TOKEN`).
- ✅ **ESP32 holds no secrets** — profile cache is opaque IDs + monotonic expiry only.
- ✅ **Public screens show broad status only** — door-ui privacy rules keep names of unenrolled people, locations, calendars, diagnostics, and private photos off public routes.
- ✅ **Ambient egress is outbound-only and credential-scoped to the NUC** (see inventory below).

## Ambient network-egress inventory (from T-690)

| Adapter (NUC-side) | Outbound | Auth | Timeout |
|---|---|---|---|
| BirdNET | BirdNET-Go HTTP (local) | none | 5 s |
| Satellites | Celestrak TLE fetch | none | fetch + 7-day cache |
| Aircraft | OpenSky `states/all` | optional basic | 10 s |
| Printer | OctoPrint `/api/job` (read-only) | `X-Api-Key` | 5 s |
| Food | none (local) | — | — |

Credentials live only in `wallboard-worker` settings on the NUC. **At deployment:** allow the NUC egress only to these hosts.

## Home Assistant inbound webhook (port 8123)

Added 2026-09-10. HA is LAN-only, but the LAN is a shared dorm corridor and the one inbound path HA exposes is authenticated by nothing but the secrecy of a webhook id. `integrations/home-assistant/config/automations.yaml` forwards whatever arrives on it to control-plane-api **admin-authenticated** as a `focus_shortcut` presence update — which outranks geofence and calendar (ADR-0035) and shows on the public wallboard. The id was a literal string in git; it is now `DOORBOARD_PRESENCE_WEBHOOK_ID` in `.env`, delivered through the container environment via `!env_var`, and the automation keeps `local_only: true` on top of it.

- ☐ **At deployment:** confirm `DOORBOARD_PRESENCE_WEBHOOK_ID` is a generated value (`openssl rand -hex 32`), not the template's `CHANGE_ME`, and not the pre-2026-09-10 literal `doorboard-presence-label`. Compose refuses to start `home-assistant` when it is unset, but cannot tell a placeholder from a secret.
- ☐ Confirm port 8123 is not forwarded on the router and is bound to the LAN interface only (`LAN_BIND_ADDR`).

**Rotation** (when a phone is lost, a Shortcut is shared, or on the token-rotation cadence in [token-rotation.md](token-rotation.md)):

1. Generate a new id: `openssl rand -hex 32`. Replace `DOORBOARD_PRESENCE_WEBHOOK_ID` in the NUC's `.env`.
2. Recreate the container so it picks up the environment: `docker compose -f infra/compose/docker-compose.yml --env-file .env up -d home-assistant`.
3. Update the phone Shortcut's URL to `http://<nuc-lan-host>:8123/api/webhook/<new id>` and fire it once; confirm the door's presence tile changes.
4. Confirm the old id is dead. HA answers an unknown webhook id with an empty `200` (deliberately, to defeat enumeration), so check `docker compose logs home-assistant` for `Received message for unregistered webhook` rather than trusting the status code.

The blast radius of a leaked id is bounded but real: an attacker can set any broad presence label on the door (including clearing one), which persists on the public wallboard until the next real Focus change or `PRESENCE_WEBHOOK_MAX_AGE_S` expires it. They cannot read anything, cannot reach the admin token (it never leaves the container), and cannot affect the door path (ADR-0002).

## Door-Pi egress: the public relay (ADR-0016, ADR-0017)

The relay gives the door Pi its **only** internet egress — one origin, two services, outbound only. Everything else it does is LAN-local.

| Direction | Endpoint | Auth | Carries |
|---|---|---|---|
| door-visiond → relay | `VISIOND_RELAY_BASE_URL` only, HTTPS enforced in code | `VISIOND_RELAY_DEVICE_TOKEN` bearer | door public key, consent text, invite id + `sha256(secret)`, acks; collects AEAD ciphertext |
| door-api → relay | `DOOR_API_VISITOR_RELAY_BASE_URL` only, HTTPS enforced in code | `DOOR_API_VISITOR_RELAY_DEVICE_TOKEN` bearer (**different token**) | public session snapshot (ADR-0017 §2: ring state, current poll, `sha256(session token)`); collects visitor notes/votes |
| relay → Pi | **none** | — | there is no inbound path; no port, no tunnel |

**At deployment:**

- ☐ Allow the door Pi egress to that one origin (443) and nothing else. `HttpRelayTransport` refuses any non-HTTPS base URL except loopback, but the firewall should not rely on that.
- ☐ Confirm the token pairs match and none is in git (`.env.example` only): `RELAY_DEVICE_TOKEN` ↔ `VISIOND_RELAY_DEVICE_TOKEN`, and `RELAY_VISITOR_DEVICE_TOKEN` ↔ `DOOR_API_VISITOR_RELAY_DEVICE_TOKEN`.
- ☐ Confirm the two device tokens are **different values**. Reusing one defeats the scope split (ADR-0017 E-17) and hands a door-api compromise the enrollment surface.
- ☐ Confirm the relay's environment contains **no** private key and no door-reachable credential. It should hold exactly the two device tokens as Pages secrets and the D1 binding (ADR-0016 E-9, ADR-0043).
- ☐ Confirm `GET /api/health` on the deployment answers `{"service": …, "status": "ok"}` publicly — that body is deliberately all the public gets; `door_checked_in` and the pending counts are returned only when the request presents the door-visiond device token — and that production is reachable without a Cloudflare Access rule or preview-only deployment in front of it (a protected production deployment silently breaks every phone).
- ☐ Confirm the Vercel-era deployment is decommissioned ([relay-cloudflare-deploy.md](relay-cloudflare-deploy.md) §8): tokens rotated, Vercel project and Upstash database deleted, `apps/public-relay/.env.local` removed from the laptop. Until then two relays honour the door's tokens.
- ☐ Leave `VISIOND_RELAY_BASE_URL` unset on any door that should not offer phone enrollment. Unset means the poller never starts and no sealing key is generated.

- ☐ Confirm the visitor QR falls back correctly: with the relay blocked at the firewall, `GET /visitor-relay-status` reports `qr_target: "lan"` and the wallboard QR still works from the house wifi (ADR-0017 E-19).

**Blast radius if the relay is fully compromised** (documented so it can be checked against reality, not re-derived under pressure): the attacker gets AEAD ciphertext they hold no key for, plus timing metadata. They cannot read a face or a name, and cannot enroll anyone — the Pi re-verifies every invite against its own database (E-11). They *can* deny service, and they *can* serve malicious JavaScript to someone enrolling during the compromise; that residual risk is accepted and disclosed in the consent statement, with the at-door flow as the alternative (ADR-0016 §9).

For the **visitor** surface the answer is different and should not be conflated: an attacker there reads guestbook notes, poll choices, and ring timings — content already displayed on a wallboard in a shared hallway. They cannot reach identity, media, or diagnostics, because the snapshot is an eight-field allow-list enforced by a rejecting parser (ADR-0017 §2, E-15), and they cannot forge a visitor session because the relay holds only `sha256(token)` and no HMAC secret (E-16).

## Stolen-Pi drill ⏸ (deferred — requires hardware; runbook ready)

Procedure to execute on real hardware (documents the T-301 threat model against the built system):
1. Enumerate actual SSD contents (enrollment DB, privacy state, pending media) and confirm no admin secrets / no NAS-admin credential present.
2. Attempt cross-scope operations with the Pi's tokens against the NUC — expect `401/403` for anything beyond `ingest`/`config` scope.
3. Execute [token-rotation.md](token-rotation.md) revocation; **measure time-to-revoke** and confirm the stolen tokens stop working.
4. Confirm the outcome matches ADR-0007/ADR-0009 residual-data claims, or file a correction.

## Physical review ⏸ (deferred — requires hardware, with owner)

- Enclosure lock; USB/microSD not accessible without opening; watchdog restart on power-cycle; offline boot to operational state.

## Findings

**None blocking.** No issues filed. Deployment-time (☐) and hardware (⏸) items above are the pre-go-live actions; they are network/physical controls, not code defects, and do not block T-790's software sign-off. This checklist should be re-walked with every line dated ✅ on the real network/hardware before the system faces a real hallway.
