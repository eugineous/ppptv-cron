# ppptv-cron

Scheduler for the [PPP TV](https://ppptv.online) auto-newsroom. All logic and secrets live server-side on the main site ([`ppp-tv-site-final.vercel.app`](https://ppp-tv-site-final.vercel.app)) — this repo only holds the GitHub Actions workflows that trigger it on a schedule, plus the JSON state files those endpoints read/write.

## What it does

Two scheduled workflows call authenticated cron endpoints on the PPP TV site:

- **`collector`** (`.github/workflows/collector.yml`) — runs every 15 minutes (with a 0–4 minute jitter) and hits `POST $SITE/api/cron/collect`. This tells the newsroom backend to sweep its news sources, paraphrase and byline new stories, publish them to the site, and queue the best ones for social posting.
- **`auto-newsroom`** (`.github/workflows/auto-newsroom.yml`) — runs every hour (with a 0–18 minute jitter, so posts never land at a predictable minute and look organic to Meta's spam heuristics) and hits `$SITE/api/cron/auto-post` to publish the freshest queued story to Instagram + Facebook. Once a day (the 00:xx UTC run) it also pings `$SITE/api/cron/ping-search-engines` (IndexNow) to keep search engines fresh.

Both workflows authenticate with a `CRON_SECRET` bearer token stored as a GitHub Actions secret, use a `concurrency` group so overlapping runs don't stack, and can also be triggered manually via `workflow_dispatch`.

## Tech stack

- **GitHub Actions** (`ubuntu-latest` runners, cron + `workflow_dispatch` triggers) — this repo is scheduling infrastructure only, no application code or runtime dependencies.
- Plain `curl` in `run:` steps to call the site's cron API.
- `data/*.json` — state snapshots written back by the site's cron endpoints (posted-log, queue, story map, chart history, last-tick timestamps). These are data artifacts, not configuration you edit by hand.

## How it's scheduled / deployed

There is nothing to deploy from this repo — the workflows themselves *are* the deployment. Once pushed to `main`, GitHub Actions runs them on the cron schedules defined in each `.yml` file (`*/15 * * * *` for the collector, `3 * * * *` for auto-newsroom). The actual application logic (collecting stories, posting to Meta, etc.) lives in the separate PPP TV site repo and is invoked over HTTPS.

Required repository secret:

- `CRON_SECRET` — bearer token accepted by the site's `/api/cron/*` endpoints. Must match the value configured on the site.

## Running locally

There's no app to run locally — this repo only contains GitHub Actions YAML. To exercise the same calls the workflows make, you can replicate a step by hand:

```bash
# Trigger the collector
curl -H "Authorization: Bearer $CRON_SECRET" https://ppp-tv-site-final.vercel.app/api/cron/collect

# Trigger the auto-poster
curl -H "Authorization: Bearer $CRON_SECRET" https://ppp-tv-site-final.vercel.app/api/cron/auto-post
```

To test a workflow itself without waiting for its schedule, use `workflow_dispatch` from the Actions tab or:

```bash
gh workflow run collector.yml --repo eugineous/ppptv-cron
gh workflow run auto-newsroom.yml --repo eugineous/ppptv-cron
```
