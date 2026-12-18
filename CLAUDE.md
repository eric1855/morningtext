# morningtext — notes for the daily brief routine

## Data refresh (do this before reading data/latest.json)
GitHub's scheduled cron for `prefetch.yml` is unreliable: runs land hours late (e.g. 16:44 UTC for a 12:15 UTC slot), so the 7:15am ET data is usually missing at 8am.
A SessionStart hook (`.claude/settings.json`) now dispatches the prefetch workflow when the session starts. If its output says it failed, or you are unsure it ran, dispatch it yourself:

    gh api -X POST repos/eric1855/morningtext/actions/workflows/prefetch.yml/dispatches -f ref=main

The run takes ~1-2 min. Start your WebSearches meanwhile, then poll every ~30s, for up to 5 min:

    git fetch -q origin main && git show origin/main:data/latest.json | python3 -c 'import json,sys;print(json.load(sys.stdin)["fetched_at_utc"])'

Once `fetched_at_utc` is within the last 15 min, run `git checkout -B main origin/main` and read `data/latest.json`.
If the data never refreshes, use the newest file, state its age in the brief's data note, and backfill via WebSearch.

## Pushing
The cloud session starts on a `claude/*` branch, so a plain `git push origin main` pushes a stale local `main` and is rejected.
Either work on `main` (`git checkout -B main origin/main` as above) or push with `git push origin HEAD:main`.
Confirm with `git ls-remote origin main` that the remote tip is your commit.
