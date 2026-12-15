# Whisper — Tesla Software Rollout Tracker

Unofficial Tesla software rollout dashboard for **Whisper**, a US-market 2025 Model 3 Highland Long Range RWD (AI4/HW4).

## Site

After GitHub Pages is enabled, the expected URL is:

https://leultewolde.github.io/whisper-tesla-tracker/

### Enable GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Set **Branch** to **main** and **Folder** to **/(root)**, then save.
4. Wait for GitHub's Pages deployment to complete and open the published URL.

## Structure

- `index.html` — self-contained responsive UI, Chart.js charts, and data rendering.
- `data/rollout.json` — the single source of truth for displayed snapshots and milestones.
- `README.md` — setup and operational notes.

The dashboard intentionally makes **no direct connection to the vehicle**. It is **not** a live Tesla tracker: data updates when `data/rollout.json` is modified and committed. The latest successful snapshot and evidence status should be visible on every render.

### Data-update rules

When updating the JSON:

1. Research dated Tesla announcements, TeslaFi, Teslascope, Not a Tesla App, Tesla Oracle, and credible owner reporting. Attribute claims to sources and distinguish owner reports from independent confirmation.
2. Add a new `snapshots[]` entry only for actually observed measurements. Never fill missing data with guesses; use `null`.
3. Keep `updatedAt`, `updatedAtLabel`, `evidenceStatus`, and `evidenceNote` truthful. If a check fails, retain the last verified timestamp. Use `previously_reported` for backfilled historical reports; `verified` only for data verified during an update.
4. Update `releases[]` counts and release phases, `milestones[]`, `events[]`, and `outlook` when evidence justifies it.
5. Tracker installs and pending counts are **samples**, not the Tesla fleet. Hardware-generation compatibility is not the same as an individual OTA offer.
6. Do not expose VINs, Tesla API tokens, account details, or exact vehicle location.
7. Maintain valid JSON; do not delete older snapshots just to shorten the file.

For edits via the ChatGPT GitHub connector, fetch the latest `data/rollout.json` SHA and use `update_file` to commit a replacement. Preserve historical data and any independent user edits.

## Design

No build system or secret keys needed. The site uses static HTML/CSS/JavaScript and loads Chart.js from a CDN (the chart table remains visible if charts cannot load).


### Briefing layout and imagery

The top section is an editorial **rollout news carousel** populated from `events[]`, next to a prominent **estimated delivery window** from `outlook`. The ETA is explicitly scenario-based, not individual vehicle availability. Keep events time-stamped and evidence-based; no synthetic breaking-news headlines.

The Stealth Grey vehicle render is stored at `assets/whisper-hd.webp` (cropped high-resolution official Tesla compositor output). A manually runnable GitHub Action at `.github/workflows/vehicle-render.yml` can refresh this one-time asset, while the previous illustration remains a fallback. The configurator render is illustrative, not a direct feed from Whisper's camera or Tesla account. The palette is graphite, steel gray, and muted teal.

## Important

This project is independent and unaffiliated with Tesla, Inc. Source links and rollout counts are informational and cannot predict availability for a particular car.
