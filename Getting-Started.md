# Getting Started

![Scan box](images/scan-box.png)

A first-visit onboarding wizard covers this same walkthrough in-app the
moment you first open the Web UI, with your actual configured scan roots
shown live rather than as a generic example. Dismiss it once you've read
it — it won't show again — and reopen it anytime from the **?** button in
the header.

## Scan roots

MageWiki-AI never gets access to an arbitrary path on your server — a
running container can only see directories you've explicitly mounted.
Before you can scan anything, set at least one `MAGEWIKI_SCAN_ROOT_1` (and
optionally `_2`/`_3`) in `.env` to a host directory that contains the
store(s) or module(s) you want to scan, then run `make up` again so the mount
takes effect.

The Modules page shows exactly what's configured as a small line under the
Scan box ("Scannable under: ..."), so you never have to go check
`docker-compose.yml` to remember what you set up.

## Running a scan

Open **Modules**, paste the absolute path to a Magento store or a single
module (it must be under one of your configured scan roots) into the Scan
box, and click **Scan**. A progress bar and a scrolling log appear — for a
large store (hundreds of modules) this can take several minutes, since each
module gets real HTTP calls out to the PHP static-analysis sidecar and to
Packagist/GitHub for CVE and version checks.

If anything fails, check the warnings shown under the scan result first —
every per-module failure is reported there, not just a silent lower module
count — before digging into `docker compose logs api`.

## What a second scan costs

Nothing, if nothing changed. Every file gets a SHA256 hash; a scan only
re-analyzes files whose hash is different from last time. Removed files
delete their indexed chunks too, so chat never cites a class that no longer
exists. This is why re-scanning a store nightly (the built-in cron does
this automatically) is cheap — only your team's actual commits since
yesterday cost anything.

## Scans that run by themselves

Every known store is scanned again each night at 03:00 (UTC in the Docker
setup). To see changes right after a deploy, call the webhook from your CI;
the README shows
[how](https://github.com/michalper/magewiki#rescan-on-every-push).

If you set `ALERT_WEBHOOK_URL`, for example to a Slack webhook, you get one
message when a scan finds a new hardcoded secret or a new known vulnerability.
`DIGEST_WEBHOOK_URL` sends a summary of the week every Monday. Both are off by
default.

## Updating MageWiki-AI

Run `git pull && make up`. It rebuilds the application and updates the
database; your data and settings are kept.

## Scanning a directory of stores at once

If you keep multiple stores side by side under one parent directory (a
common layout on a shared server), you don't need to scan each one
separately. Point the Scan box at the parent directory and MageWiki-AI
detects the store-shaped children underneath it and scans all of them in
one pass — the result tells you how many stores it found. See
[Repos](Repos) for what you get once you've scanned more than one store:
cross-store module overlap and version drift.
