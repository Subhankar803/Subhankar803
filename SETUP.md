# Setup Guide — Subhankar803 GitHub Profile

## Files in this repository

- `README.md` — Main GitHub profile README for `Subhankar803`
- `3d-city.gif` — Animated 3D neon city banner used in Section 10
- `activity-graph.svg` — 30-day public contribution activity graph (auto-updated by GitHub Actions)
- `assets/wakatime-dashboard.svg` — WakaTime coding analytics dashboard SVG (auto-updated by GitHub Actions)
- `.github/scripts/generate_activity_graph.py` — Script that builds `activity-graph.svg`
- `.github/workflows/activity-graph.yml` — Runs daily & on push to update `activity-graph.svg`
- `.github/workflows/snake.yml` — Generates the contribution snake SVG on the `output` branch
- `.github/workflows/waka-readme.yml` — Updates `assets/wakatime-dashboard.svg` every 6 hours via WakaTime
- `.github/workflows/metrics.yml` — Optional `lowlighter/metrics` workflow generating `github-stats.svg`, `top-languages.svg`, and `contribution-calendar.svg`

## How to push to your GitHub profile repo

1. Open a terminal inside this folder (`Subhankar803`) and push to your existing profile repository (`https://github.com/Subhankar803/Subhankar803`):
   ```bash
   git init
   git branch -M main
   git remote add origin https://github.com/Subhankar803/Subhankar803.git
   git add .
   git commit -m "Upgrade GitHub profile README and workflows"
   git push -f origin main
   ```
   *(Or clone `https://github.com/Subhankar803/Subhankar803.git` and copy all files—including the `.github` folder—into it, then commit and push.)*

## Enable GitHub Actions permissions & secrets

1. Open `https://github.com/Subhankar803/Subhankar803/settings/actions`.
2. Under **Workflow permissions**, select **Read and write permissions** and click **Save** (required so workflows can commit generated SVGs and publish the `output` branch for the snake animation).
3. Open **Settings → Secrets and variables → Actions → New repository secret**:
   - **`WAKATIME_API_KEY`** *(required for Section 08)* — Your WakaTime Secret API Key from https://wakatime.com/settings/api-key.
   - **`METRICS_TOKEN`** *(optional, for `metrics.yml`)* — A GitHub Personal Access Token (classic) with public read access (no scopes needed for public metrics).
4. Open the **Actions** tab and manually run:
   - **Generate Contribution Snake** (creates the `output` branch so Section 07 renders)
   - **Generate Contribution Activity Graph** (updates `activity-graph.svg`)
   - **WakaTime Stats Dashboard** (updates `assets/wakatime-dashboard.svg` once `WAKATIME_API_KEY` is added)
   - **Generate GitHub Profile Analytics** (optional, once `METRICS_TOKEN` is added)
