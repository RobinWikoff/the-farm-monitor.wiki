# Operations Reference

## Purpose
Operational runbook for secrets management, repository protection, and recovery procedures.

## Secrets: What Is Not in Git

| Secret | Where it is used | Where to store it |
|---|---|---|
| `VISUAL_CROSSING_API_KEY` | Live weather and AQI data (app + CI live tests) | Streamlit Cloud secrets + personal password manager |
| `.streamlit/secrets.toml` (local dev file) | Local Streamlit development only | Never commit; regenerate from password manager |

Rules:
- `.streamlit/secrets.toml` is gitignored and must never be committed.
- If a secret is accidentally committed, rotate it immediately and purge exposed history.
- GitHub secret scanning should remain enabled.

## Restore Procedure

### Step 1: Re-clone and bootstrap
```bash
git clone https://github.com/RobinWikoff/the-farm-monitor.git
cd the-farm-monitor
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### Step 2: Restore local secrets
Create `.streamlit/secrets.toml`:
```toml
VISUAL_CROSSING_API_KEY = "<key from password manager>"
ENV = "dev"
```

### Step 3: Re-connect Streamlit Cloud deployment
1. Log in to `share.streamlit.io`.
2. Create app pointing to `RobinWikoff/the-farm-monitor`, branch `main`, file `app.py`.
3. Add cloud secrets: `VISUAL_CROSSING_API_KEY` and `ENV = "prod"`.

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
