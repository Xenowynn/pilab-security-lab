# 09 — MISP Deployment (Mac, Docker)

**Date:** 2026-12-10
**Host:** MacBook Pro 2019 (Intel i7, 16 GB) — Docker Desktop 29.10.1
**MISP version:** 3.0.0 (official `MISP/misp-docker`)

## Objective
Deploy MISP as the threat-intelligence platform for the detection pipeline: reachable only
over Tailscale with verified TLS, hardened, seeded with lab indicators, and queryable from
the Wazuh manager on the Pi.

## Architecture
- SIEM (Wazuh) on the Pi; TI (MISP) on the Mac; connected over an ACL-controlled tailnet.
- MISP published only on the Mac's Tailscale IP: `https://100.125.75.26:8443`.
- Stack (7 services): misp-core, misp-modules, misp-nginx, MariaDB 10.11, Valkey 7.2,
  SMTP relay, misp-core-init (one-shot).

## Steps Completed
1. **Docker Desktop (Intel build) installed.** CLI "System" mode (symlinks in
   `/usr/local/bin`) failed to apply twice; used Docker's documented User mode instead:
   `export PATH="$HOME/.docker/bin:$PATH"` in `~/.zshrc`.
2. **Engine hang resolved.** After repeated Settings "Apply & restart" cycles, every
   `docker` call hung while the host reached ghcr.io in 0.19s. Full quit + relaunch fixed it.
3. **Resources verified:** 12 CPUs / 7.8 GiB RAM for the Docker VM (no change needed).
4. **Deployment cloned to `~/misp-docker`** — deliberately outside this repo so `.env`
   secrets can never be committed.
5. **`.env` configured** (`chmod 600`): `BASE_URL`, admin email/org, and six secrets
   generated with `openssl rand` (admin password 24 chars, API key 40 hex, encryption key,
   MySQL user/root, Redis). Secrets never printed; only lengths verified. Admin password
   stored in macOS Keychain (service `misp-admin`).
6. **Exposure restricted:** nginx ports bound to the Tailscale IP only via
   `NGINX_HTTP_PORT=100.125.75.26:8080` and `NGINX_HTTPS_PORT=100.125.75.26:8443`.
   Unprivileged ports chosen because Docker Desktop cannot bind ports <1024 on a
   non-localhost IP without its privileged helper.
7. **TLS:** self-signed RSA-3072 cert with `subjectAltName=IP:100.125.75.26`, placed at
   `~/misp-docker/ssl/{cert,key}.pem` (nginx refuses to start on HTTPS without them).
   Expires **2029-03-15**.
8. **Plaintext credential logging disabled:** `DISABLE_PRINTING_PLAINTEXT_CREDENTIALS=true`.
9. **Tailscale ACL grant added** (Pi → Mac, TCP 8443 only).
10. **Seeded** event 1 ("PilabSOC lab - SSH brute-force test indicators") with 3
    `to_ids` attributes: `203.0.113.50`, `198.51.100.23`, `ssh-brute.example.net`
    (RFC 5737 / RFC 2606 reserved values). Definition: `configs/misp/sec09-event.json`.

## Key Commands
```bash
git clone --depth 1 https://github.com/MISP/misp-docker.git ~/misp-docker
cp -n template.env .env && chmod 600 .env
openssl rand -hex 20            # API key (40 hex)
security add-generic-password -a admin@pilab.local -s misp-admin -w "$P" -U
openssl req -x509 -newkey rsa:3072 -sha256 -days 825 -nodes \
  -keyout ssl/key.pem -out ssl/cert.pem -subj "/CN=misp.pilab" \
  -addext "subjectAltName=IP:100.125.75.26"
docker compose pull
docker compose up -d
```

Tailscale grant added:
```hujson
{"src": ["pilab"], "dst": ["macbook"], "ip": ["tcp:8443"]},
```

## Validation Results
| Test | Result |
|---|---|
| All services healthy | db, redis, misp-core, misp-modules, misp-nginx healthy; mail up; init Exited (0) |
| Mac → MISP HTTPS (cert verified) | HTTP 200, `ssl_verify_result=0`, 0.64s |
| Bound to Tailscale only | `127.0.0.1:8443` → connection refused |
| API key auth | `/users/view/me.json` → admin@pilab.local / role admin / org PilabSOC |
| Credentials in logs after fix | API key: 0 occurrences, password: 0 occurrences |
| Pi → Mac TCP 8443 **before** grant | timed out (exit 1) |
| Pi → Mac TCP 8443 **after** grant | succeeded (exit 0) |
| Pi → MISP HTTPS (cert verified) | HTTP 200, `ssl_verify_result=0`, 0.43s |
| Pi → Mac TCP 8080 (not granted) | timed out — grant is port-scoped |
| Event creation via API | event 1, 3 attributes, tag `tlp:clear` |
| Pi restSearch `203.0.113.50` | **hit** — value + event info returned |
| Pi restSearch `203.0.113.99` | **no match** |

## Security Considerations
- **Least exposure:** MISP binds to the Tailscale interface only; the tailnet ACL is the
  single enforcement point (consistent with Sec 02/03 finding that Tailscale, not UFW,
  governs tailnet traffic). Grant is one direction, one port, one protocol.
- **Secrets hygiene:** generated, never displayed, `.env` owner-only, outside the public
  repo; API key passed to the Pi via SSH stdin into a 0600 temp file (never on argv).
- **Default credentials eliminated:** MariaDB and Redis passwords replaced template defaults.
- **Logs:** plaintext credential printing disabled; prior log lines discarded with the
  recreated container.
- **TLS verified end to end** with the lab cert as trust anchor — no `-k` / verify-off.
- **Distribution 0** (own org only) on the seed event; no external sharing.

## Lessons Learned
- `misp-modules` and first-boot `misp-core` exceed Compose's dependency health-wait on
  this Intel Mac; re-running `docker compose up -d` once healthy completes the start.
- Unfiltered `docker compose config` prints every secret — always filter its output.
- Long single-line pastes get truncated in the terminal; use short commands or
  backslash-continued lines.
- Bound long-running commands with `perl -e 'alarm N; exec @ARGV' <cmd>` (macOS has
  no `timeout`).

## Open Items (parked)
- Image tags are `:latest` — pin versions for reproducibility.
- Verify the stack recovers on its own after a Mac reboot (dependency waits + Tailscale
  must be up before nginx binds 100.125.75.26).
- Cert renewal before 2029-03-15.
- Docker Desktop privileged helper / System CLI mode not working.
- Built-in `wazuh_cdb_publish` MISP action module noted as a candidate path for Sec 11.
