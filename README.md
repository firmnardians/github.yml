# github.yml

[![Scheduler](https://github.com/firmnardians/github.yml/actions/workflows/scheduler.yml/badge.svg)](https://github.com/firmnardians/github.yml/actions/workflows/scheduler.yml)

A small GitHub Actions example: a scheduled workflow that writes the current UTC time to a file, then commits and pushes the change.

## How it works

The [Scheduler workflow](.github/workflows/scheduler.yml) runs once a day at 02:17 UTC (09:17 WIB):

1. Checks out the `master` branch.
2. Writes the current UTC time to [`TIME_COMMIT`](TIME_COMMIT).
3. Commits the change as `chore: auto commit`.
4. Pushes it to `master` with the built-in `GITHUB_TOKEN`.

GitHub may delay or skip scheduled runs when it is busy, so the exact time can vary.

## Run it manually

Open **Actions** → **Scheduler** → **Run workflow**.

## Workflow setup

- The token is limited to `contents: write`.
- `actions/checkout` is pinned to a full commit SHA.
- A `concurrency` group keeps runs from overlapping.

## Use it in your own repository

1. Copy `.github/workflows/scheduler.yml` into your repository.
2. Change `user.name` and `user.email` to your own.
3. Replace `master` if your default branch has another name.
4. Adjust the `cron` schedule. Times are in UTC.

## Files

| File | Purpose |
| --- | --- |
| `.github/workflows/scheduler.yml` | The scheduled workflow |
| `TIME_COMMIT` | Time of the last successful update |
