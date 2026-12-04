# zain-render

Public repo used only as a free render box for the Zain videos (Remotion).
GitHub's standard runners are free and unlimited on public repositories: 4 CPU, 16 GB RAM, 14 GB disk.

## How it runs
1. The Remotion project is pushed to this repo (package.json, remotion.config.ts, src/, assets/).
2. Actions tab -> "render" -> Run workflow, fill in the composition id, props JSON, output path.
3. The finished file appears under the run's Artifacts as `render-<run number>.zip`.

## Notes
- Free artifact storage is 500 MB per account, artifacts are kept 7 days. For long 1080p renders upload the file somewhere else (Hugging Face) instead of keeping many artifacts.
- Job limit is 90 minutes here; GitHub's hard cap is 6 hours.
- `--concurrency=4` matches the runner's 4 cores. Raise it only if frames are cheap.
- Nothing in this repo costs money. No paid runners, no storage add-ons.
