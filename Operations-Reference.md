# Operations Reference

## Purpose
Operational runbook for secrets management, repository protection, and recovery procedures.

## Secrets: What Is Not in Git

| Secret | Where it is used | Where to store it |
|---|---|---|
| `VISUAL_CROSSING_API_KEY` | Live weather and AQI data (Rust service on Pi + CI live tests) | Pi `.env` file + personal password manager |

Rules:
- The key lives at `/home/robinwikoff/farm-monitor/.env` on the Pi as `VISUAL_CROSSING_API_KEY=<key>`.
- If a secret is accidentally committed, rotate it immediately and purge exposed history.
- GitHub secret scanning should remain enabled.
- `.streamlit/secrets.toml` is no longer used (Streamlit decommissioned 2026-06-25).

## Restore Procedure (Rust/Pi production)

### Step 1: Re-clone and build
```bash
git clone https://github.com/RobinWikoff/the-farm-monitor.git
cd the-farm-monitor/rust
CC_aarch64_unknown_linux_gnu=aarch64-linux-gnu-gcc \
  CARGO_TARGET_AARCH64_UNKNOWN_LINUX_GNU_LINKER=aarch64-linux-gnu-gcc \
  cargo build --release -p farm-monitor-api --target aarch64-unknown-linux-gnu
```

### Step 2: Deploy binary to Pi
```bash
scp rust/target/aarch64-unknown-linux-gnu/release/farm-monitor-api \
  robinwikoff@farm-monitor-pi.local:/tmp/farm-monitor-api.new
ssh robinwikoff@farm-monitor-pi.local \
  'sudo systemctl stop farm-monitor && \
   sudo cp /tmp/farm-monitor-api.new /home/robinwikoff/farm-monitor/farm-monitor-api && \
   sudo chmod +x /home/robinwikoff/farm-monitor/farm-monitor-api && \
   sudo systemctl start farm-monitor'
```

### Step 3: Restore Pi secrets
On the Pi, edit `/home/robinwikoff/farm-monitor/.env`:
```
VISUAL_CROSSING_API_KEY=<key from password manager>
FM_BIND_ADDR=0.0.0.0:8080
```
Then `sudo systemctl restart farm-monitor`.

### Step 4: Verify
```bash
curl http://farm-monitor-pi.local:8080/healthz
curl http://farm-monitor-pi.local:8080/dashboard | grep 'Current source'
```
Expected: `visual-crossing`

## Repo Access and Protection Policy

### Branch protection on `main`
Recommended protections:
- Require status checks before merge:
  - Ruff format check
  - Unit and integration tests (non-live)
- Require up-to-date branch before merge.
- Disallow force pushes.
- Disallow deletion of `main`.

### Fork PR Actions approval gate
Set GitHub Actions to require approval for all outside collaborators.

### Collaborator access
- Solo-owner default.
- Review collaborator list periodically.

### Account security
- Keep 2FA enabled.

## Periodic Offsite Backup
- Workflow: `.github/workflows/bundle-backup.yml`
- Trigger manually from GitHub Actions UI.
- Bundle artifacts retained for 90 days.
