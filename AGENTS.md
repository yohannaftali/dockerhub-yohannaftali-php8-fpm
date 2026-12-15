# AGENTS.md

> **READ THIS FIRST.** Every AI agent working in this repository (Claude, Gemini, Copilot,
> Cursor, ...) must read this file before doing anything else. It is the single source of
> truth for what this project is and how to work on it. After any structural change
> (new file, new workflow, new tag, changed secret), update this file in the same change.
>
> **Compaction rule:** keep this file describing the *current* state. Put dated history in
> [`CHANGE_HISTORY.md`](CHANGE_HISTORY.md).

## Repository

- remote: https://github.com/yohannaftali/dockerhub-yohannaftali-php8-fpm
- platform: GitHub (use the `gh` CLI; it is already authenticated on the maintainer's machine)
- default branch: `main`
- Docker Hub images (one repository per PHP version): `yohannaftali/php8.0-fpm`,
  `yohannaftali/php8.1-fpm`, `yohannaftali/php8.2-fpm`,
  `yohannaftali/php8.4-fpm`, `yohannaftali/php8.5-fpm`,
  `yohannaftali/php8.6-fpm` (no 8.3)

## Big Picture

A tiny repo that builds and publishes [PHP-FPM](https://hub.docker.com/_/php) 8.x images with
common extensions, redis/imagick/igbinary, sendmail and Composer. There is no application
code: the product is the Docker Hub images and their listings.

```
8.X/Dockerfile (8.0/8.1: debian:trixie + Sury PHP; 8.2+: official php) ──► GitHub Actions (8.0/8.1/8.2/8.4/8.5/8.6 × native amd64+arm64 runners, merged) ──► Docker Hub yohannaftali/php8.X-fpm
README.md  ──► peter-evans/dockerhub-description / scripts/dockerhub-update.sh ──► each Hub overview
```

Origin: `php8.0-fpm`, `php8.1-fpm` and `php8.2-fpm` were originally pushed in 2023 without a source
repository. The Dockerfile here was reconstructed from `docker history` of those images
(2026-10-05). Since 2026-10-22 each PHP version has its own `<version>/Dockerfile`.

## Repository Layout

```
<version>/Dockerfile             # 8.2, 8.4, 8.5, 8.6: FROM php:8.X-fpm; 8.0, 8.1: FROM debian:trixie + Sury packages; extensions, sendmail, composer
README.md                        # human docs AND the Docker Hub overview (synced as-is to all repos)
AGENTS.md / CHANGE_HISTORY.md    # agent guide / dated history
CLAUDE.md                        # points agents at this file
.env.example                     # variable names only; real .env is git-ignored
.github/workflows/docker-publish.yml   # build+push matrix, then description sync
.github/workflows/keepalive.yml        # monthly: re-enables the scheduled workflows
scripts/dockerhub_update.py      # Docker Hub API helper for all repos (stdlib only, run via uv)
scripts/dockerhub-update.sh|.ps1 # bash / PowerShell wrappers around `uv run`
.claude/skills/                  # planner, coder, tester, reviewer, updater (see below)
```

## Key Facts

- **Versions** are the `php` matrix in both jobs of `docker-publish.yml` and `VERSIONS` in
  `scripts/dockerhub_update.py`. Adding or dropping a version means editing all three, adding or removing
  `<version>/Dockerfile`, **and** the table in `README.md`. Each version publishes a single tag, `latest`, to its own Hub repository.
- The workflow runs on push to `main`, weekly (Mon 03:00 UTC) and manually. Jobs:
  `build` (version × platform; amd64 on `ubuntu-latest`, arm64 on native `ubuntu-24.04-arm`, no
  QEMU) pushes each platform by digest only; `merge` (per version) joins both digests into the
  multi-arch `latest` and refuses to tag unless both platforms built; `description` syncs
  `README.md` and the per-version short description. `merge` and `description` run even when
  another version failed, so one broken version does not block the rest.
- Do not push `latest` by hand while CI runs: a local `docker push` is amd64-only and overwrites
  the multi-arch tag. To restore, re-point it: `docker buildx imagetools create -t <repo>:latest <repo>@<multi-arch digest>`.
- GitHub disables scheduled workflows after 60 days without repository activity. `keepalive.yml`
  (1st of each month, 04:00 UTC, and manually) re-enables `docker-publish.yml` and itself through
  the API, which resets that timer. If the weekly rebuild stops anyway, check `gh workflow list --all`
  for `disabled_inactivity` and run `gh workflow enable docker-publish.yml`.
- **Secrets** (GitHub repo secrets): `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN` (Docker Hub PAT,
  scope *Read, Write, Delete*; description updates need Delete scope).
- **Categories cannot be set via the Docker Hub API** (it silently ignores them). They are set
  by hand in the web UI for each repository. Not set yet.
- `README.md` is published verbatim as every Hub overview: keep it self-contained, no
  repo-relative links that only work on GitHub.
- Related repos: `dockerhub-yohannaftali-php7-fpm` (PHP 7.4) and `dockerhub-yohannaftali-php7.0.33-fpm`
  (PHP 7.0.33). Legacy duplicate Hub repos for other images are frozen, see those repos' notes.

## Conventions & Guardrails

- Never commit `.env` or any token. `.env.example` holds names and placeholders only.
- Never print tokens in output, logs or commit messages. Refer to them as `$TOKEN`.
- One Dockerfile per PHP version in `<version>/Dockerfile` (decided 2026-10-22). Keep them close to
  the official image and to each other: a shared change (package, extension, entrypoint) goes into
  every file. Version-specific differences stay in that version's file only.
- PHP 8.0 and 8.1 are EOL and the official image no longer gets fixes (PHP2Shell, CVE-2026-109618/109619,
  fixed only in 8.2.35/8.4.27/8.5.12). Since 2026-10-26 `8.0/` and `8.1/Dockerfile` build `FROM debian:trixie`
  with `php<v>-*` packages from `packages.sury.org/php` (Ondřej Surý, backported fixes). They mimic the
  official layout: `php-fpm` symlink, `docker-php-entrypoint`, FPM on :9000 in the foreground, no `php.ini`,
  `PHP_INI_SCAN_DIR=:/usr/local/etc/php/conf.d`. Debian's PHP follows the OS `TZ`, so PHP there
  reports `Asia/Jakarta` (maintainer decision 2026-10-26; no `date.timezone` pin). There are no `docker-php-ext-*` helpers there; add extensions as
  `php<v>-<ext>` apt packages. 8.0/8.1 keep these two files in sync with each other (they differ only in `ARG PHP`).
  Before moving 8.2 off the official image, confirm it has really stopped receiving fixes.
- OPcache is compiled into PHP since 8.5, so `8.5/` and `8.6/Dockerfile` do not `docker-php-ext-install` it.
- The official `php:8.6-fpm` image has no `pecl`/PEAR (and is a ZTS build). `8.6/Dockerfile` installs imagick,
  igbinary and redis with PIE (`ghcr.io/php/pie:bin`). As of 2026-12-15 no stable release of them builds on 8.6, so
  it uses `imagick/imagick:dev-master`, `igbinary/igbinary:dev-master` and `phpredis/phpredis:6.4.0RC3`
  (maintainer approved). Move each to its stable release once one supports 8.6.
- xdebug is deliberately **not** installed (production images, removed 2026-10-22).
- PHP `date.timezone` is deliberately **not** set. On the official-image versions (8.2/8.4/8.5/8.6) PHP
  stays UTC (decided 2026-10-05) and `TZ=Asia/Jakarta` only affects the OS clock. On 8.0/8.1 PHP
  follows `TZ` and reports `Asia/Jakarta` (decided 2026-10-26). Do not add `date.timezone` without asking.
- These images are in use by other apps under their existing names. Never rename or delete the Hub
  repositories, and never push anything except `latest` builds of the same PHP minor version.
- Python scripts are stdlib-only and run through `uv`; bash and PowerShell wrappers stay thin and
  behave identically.
- Commit message ends with the attribution trailer configured for the session.
- Pushing to `main` publishes images to Docker Hub. Treat it as a release.

## Validation (before pushing)

```bash
docker build -f 8.2/Dockerfile -t php-test .
docker run --rm php-test php -v                       # PHP 8.2.x
docker run --rm php-test date +%Z                     # WIB (OS)
docker run --rm php-test php -r 'echo date_default_timezone_get();'   # UTC on 8.2+, Asia/Jakarta on 8.0/8.1
docker run --rm php-test composer --version
docker run --rm php-test php-fpm -t                   # config valid
uv run scripts/dockerhub_update.py status             # needs .env; read-only
```

Repeat the build for every version in the matrix (at least 8.0 or 8.1, which use the Sury-based Dockerfile). For
8.0/8.1 also check that the fixes are in: `docker run --rm php-test sh -c 'zcat /usr/share/doc/php8.1-common/changelog.Debian.gz | grep CVE-2026-109618'`.
See the `tester` skill for the full smoke test.

## Agent Skills (`.claude/skills/`)

Adapted from the sibling Docker Hub repos (no issue-tracker UI, no browser).

- **`planner`**: create/track GitHub issues with `gh`; keeps the Tracked Issues table current.
- **`coder`**: implements an issue (Dockerfile, workflow, scripts, README) per these rules.
- **`tester`**: builds each version locally, smoke-tests it, and only then opens/merges a PR.
- **`reviewer`**: post-merge audit of what landed on `main` and on Docker Hub.
- **`updater`**: no-code rebuild: compares upstream PHP (official image / Sury) with what is
  published, triggers `docker-publish.yml` via `gh workflow run`, and verifies the new version
  and both platforms on Docker Hub. Never pushes locally.

Flow: `planner` -> `coder` -> `tester` -> `reviewer`. Patch-release rebuilds: `updater` alone.

## Tracked Issues

| ID | Title | Status | Last Checked |
|----|-------|--------|--------------|

## Change Log Policy

- `AGENTS.md`: current architecture and rules only.
- `CHANGE_HISTORY.md`: one dated entry per notable change, newest first.
- Any agent making a structural change updates both files in the same change.
