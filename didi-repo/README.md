# Didi Automates — Websites

Source for both Didi Automates Vercel sites, in one repo.

## Structure
- `main/`  — main marketing site (didi-automates.vercel.app)
- `audit/` — Free Automation Audit funnel (didi-automates-audit.vercel.app)

## Deploying (one repo, two Vercel projects)
Each folder maps to its own Vercel project via the "Root Directory" setting:
- Vercel project for didi-automates.vercel.app → Root Directory: `main`
- Vercel project for didi-automates-audit.vercel.app → Root Directory: `audit`

Once connected, every `git push` to `main` auto-deploys both — no manual file drops.
didi is soo cool
