# yohannaftali/php8-fpm images

[PHP 8.x-FPM](https://hub.docker.com/_/php) images with common extensions, redis, imagick, igbinary, sendmail and Composer. The container clock is set to **Asia/Jakarta (WIB, UTC+7)**; PHP uses UTC on 8.2/8.4/8.5/8.6 and Asia/Jakarta on 8.0/8.1 (see Overview).

One image per PHP version, each in its own Docker Hub repository:

| Docker Hub repository | PHP | Pull |
| --- | --- | --- |
| [`yohannaftali/php8.0-fpm`](https://hub.docker.com/r/yohannaftali/php8.0-fpm) | 8.0 | `docker pull yohannaftali/php8.0-fpm` |
| [`yohannaftali/php8.1-fpm`](https://hub.docker.com/r/yohannaftali/php8.1-fpm) | 8.1 | `docker pull yohannaftali/php8.1-fpm` |
| [`yohannaftali/php8.2-fpm`](https://hub.docker.com/r/yohannaftali/php8.2-fpm) | 8.2 | `docker pull yohannaftali/php8.2-fpm` |
| [`yohannaftali/php8.4-fpm`](https://hub.docker.com/r/yohannaftali/php8.4-fpm) | 8.4 | `docker pull yohannaftali/php8.4-fpm` |
| [`yohannaftali/php8.5-fpm`](https://hub.docker.com/r/yohannaftali/php8.5-fpm) | 8.5 | `docker pull yohannaftali/php8.5-fpm` |
| [`yohannaftali/php8.6-fpm`](https://hub.docker.com/r/yohannaftali/php8.6-fpm) | 8.6 | `docker pull yohannaftali/php8.6-fpm` |

- Source code (Dockerfile, build workflow, scripts): <https://github.com/yohannaftali/dockerhub-yohannaftali-php8-fpm>
- Issues and feature requests: <https://github.com/yohannaftali/dockerhub-yohannaftali-php8-fpm/issues>

> **Note:** PHP 8.0 and 8.1 are end-of-life upstream, and the official `php` image no longer updates them. These two images are built on Debian 13 (trixie) with PHP from [Ondřej Surý's repository](https://packages.sury.org/php/), which backports security fixes such as PHP2Shell (CVE-2026-109618, CVE-2026-109619). PHP 8.2 receives security fixes only; 8.4, 8.5 and 8.6 are actively supported. These four use the official `php` image. There is no 8.3 image. All images are rebuilt weekly.

## Use these images

No build needed. Pull a prebuilt image straight from Docker Hub, or reference it in your `docker-compose.yml`:

```yaml
services:
  php:
    image: yohannaftali/php8.2-fpm:latest
```

## Overview

PHP 8.2, 8.4, 8.5 and 8.6 are built `FROM php:<version>-fpm`. PHP 8.0 and 8.1 are built `FROM debian:trixie` with the `php<version>-*` packages from packages.sury.org, laid out like the official image: `php-fpm` in the foreground on port 9000, `docker-php-entrypoint`, workdir `/var/www/html`, no `php.ini` (built-in defaults), and extra `.ini` files read from `/usr/local/etc/php/conf.d`. Differences for 8.0/8.1: PHP lives in `/usr/bin` and `/etc/php/<version>/`, and the `docker-php-ext-*` helpers and build toolchain are absent (install extra extensions with `apt-get install php<version>-<ext>`).

Every image adds:

- **Timezone**: `TZ=Asia/Jakarta` for the operating system (`date`, logs, cron). On 8.2, 8.4, 8.5 and 8.6, PHP's `date.timezone` is left at its default, UTC. On 8.0 and 8.1, Debian's PHP follows the OS timezone, so PHP also uses Asia/Jakarta, or whatever `TZ` you pass at runtime. Set `date_default_timezone_set()` or `date.timezone` yourself if you need a fixed value.
- **Extensions**: `gd` (freetype, jpeg, webp), `mysqli`, `pdo`, `pdo_mysql`, `zip`, `opcache`, `soap`, `iconv`, `bcmath`, `mbstring`, `pcntl`, `exif`, `intl`, `curl`, `ctype`, `simplexml`, `xml`, `ldap`, `sockets`, plus `imagick`, `igbinary` and `redis` from PECL. Xdebug is not included (production images).
- **Composer** (latest) at `/usr/local/bin/composer`.
- **Mail**: `sendmail` configured as `sendmail_path`; the entrypoint restarts it on container start.
- **Hosts entry**: the entrypoint appends the container's IP and hostname to `/etc/hosts` (needed by sendmail).
- **Tools**: `git`, `nano`, `wget`, `curl`, `openssl`, `zip`, `unzip`, and `jpegoptim`, `optipng`, `pngquant`, `gifsicle`.

## Tags

Each repository has a single tag, `latest`, rebuilt weekly (8.2/8.4/8.5/8.6 from `php:<version>-fpm`, 8.0/8.1 from Debian trixie plus Sury's packages).

## Quick start

```yaml
services:
  php:
    image: yohannaftali/php8.2-fpm:latest
    restart: unless-stopped
    volumes:
      - ./app:/var/www/html
    expose:
      - "9000"

  web:
    image: nginx:stable
    ports:
      - "8080:80"
    volumes:
      - ./app:/var/www/html:ro
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - php
```

Verify an image:

```bash
docker run --rm yohannaftali/php8.2-fpm php -v
docker run --rm yohannaftali/php8.2-fpm date +%Z                                  # WIB (OS)
docker run --rm yohannaftali/php8.2-fpm php -r 'echo date_default_timezone_get();' # UTC on 8.2+, Asia/Jakarta on 8.0/8.1
docker run --rm yohannaftali/php8.2-fpm php -m
docker run --rm yohannaftali/php8.2-fpm composer --version
```

## Updating running containers

`docker pull` only downloads the new image. A running container keeps using the image it was created from until you remove it and create it again. Data in volumes and bind mounts is kept; anything written inside the container itself is lost when it is recreated.

### With docker compose (recommended)

In the folder that has your `docker-compose.yml`:

```bash
docker compose pull          # download newer images
docker compose up -d         # recreate only the containers whose image changed
docker image prune -f        # optional: remove the old, unused images
```

To update one service only: `docker compose pull php && docker compose up -d php`.

### With plain docker run

```bash
docker pull yohannaftali/php8.5-fpm

# is the container on the old image? (different IDs = needs update)
docker inspect -f '{{.Image}}' php
docker image inspect -f '{{.Id}}' yohannaftali/php8.5-fpm

docker stop php && docker rm php
docker run -d --name php -v ./app:/var/www/html yohannaftali/php8.5-fpm
```

Recreate it with exactly the same options as before (ports, volumes, `-e` variables, network, `--restart`). If you do not remember them, read them before removing the container:

```bash
docker inspect php --format '{{json .HostConfig.Binds}} {{json .HostConfig.PortBindings}} {{json .Config.Env}} {{.HostConfig.NetworkMode}}'
```

Keeping the options in a `docker-compose.yml` turns every future update into the two commands above.

### With Portainer

The image must be on the Docker host where the stack runs (the Portainer *environment* you deployed it to), not on the host running the Portainer server. They are the same machine only when Portainer manages its own local Docker. You do not need to log in to the stack host: Portainer pulls there for you.

- **Stack**: *Stacks* -> your stack -> *Editor* -> **Update the stack**, and turn on **Re-pull image and redeploy**. Portainer pulls the image on the stack's host and recreates the stack's containers.
- **Single container**: *Containers* -> the container -> **Recreate**, and turn on **Re-pull image**.
- **Several stacks on the same host using this image**: images are stored once per host, so re-pull in the first stack only; for the others, **Update the stack** without re-pull is enough.
- **Docker Swarm**: every node that runs the service needs the image. **Re-pull image** on the stack or service update makes each node pull it. If containers stay on the old image, run `docker service update --force --image yohannaftali/php8.5-fpm <service>` on a manager.

**If the Portainer host is down**, your containers keep running: they are run by the Docker daemon on the stack host, and Portainer only manages them. Restart policies (`restart: unless-stopped`, `always`) still apply, so crashed containers and a rebooted stack host come back without Portainer, and Swarm still reschedules services. Until Portainer is back you cannot deploy, update, re-pull or view logs from its UI, and its Git auto-updates and webhooks do not run; you can still manage the containers with `docker` / `docker compose` on the stack host. Only if Portainer runs on the same machine as the stack does "Portainer down" mean the containers are down too.

Button names can differ slightly between Portainer versions.

### Notes for PHP-FPM

- Each PHP version has its own repository with a single `latest` tag, so updating only brings patch releases of the same PHP version (for example 8.5.12 -> 8.5.13). Moving to another PHP version means changing the image name, e.g. `php8.4-fpm` -> `php8.5-fpm`; test your application first.
- While php-fpm is recreated, nginx returns `502 Bad Gateway` for a few seconds; do it at a quiet time. nginx reconnects by itself; if it does not, restart nginx too.
- Check the version after updating: `docker exec php php -v`.

## Build (maintainers)

```bash
docker login

# one version
docker build -f 8.2/Dockerfile -t yohannaftali/php8.2-fpm:latest .
docker push yohannaftali/php8.2-fpm:latest
```

Multi-arch (amd64 + arm64):

```bash
docker buildx build --platform linux/amd64,linux/arm64 \
  -f 8.2/Dockerfile \
  -t yohannaftali/php8.2-fpm:latest --push .
```

## Automated publishing

`.github/workflows/docker-publish.yml` builds all versions in parallel on every push to `main`, weekly, and on manual dispatch. amd64 and arm64 each build on a native GitHub runner and are then merged into one multi-arch `latest` tag per version. It also syncs this README to each Docker Hub **overview** and sets each short **description**.

Required GitHub repository secrets:

| Secret | Value |
| --- | --- |
| `DOCKERHUB_USERNAME` | `yohannaftali` |
| `DOCKERHUB_TOKEN` | Docker Hub access token with *Read, Write, Delete* scope |

### Adding a PHP version

1. Copy the nearest `<version>/Dockerfile` to `<new version>/Dockerfile` and change its `FROM` and labels.
1. Add the version to the `php` matrix in **both** jobs of the workflow, and to `VERSIONS` in `scripts/dockerhub_update.py`.
2. Add it to the table at the top of this README.
3. Create the Docker Hub repository `yohannaftali/php<version>-fpm` (or let the first push create it) and set its category.

## Maintaining the Docker Hub repositories

- **Overview**: synced from this `README.md` by the workflow.
- **Short description**: set in the workflow (`short-description`), max 100 characters.
- **Manual sync / status**: see [Maintenance scripts](#maintenance-scripts).
- **Category**: not exposed through the API; set manually in *Repository → Settings → Categories* for each repository.

## Maintenance scripts

Helper scripts in `scripts/` manage the Docker Hub repositories from your machine. They need [uv](https://docs.astral.sh/uv/) and a `.env` file (copy `.env.example`) with `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN`. There are no other dependencies.

| Command | Action |
| --- | --- |
| *(none)* / `sync [repo]` | Push `README.md` as the overview and set the short description (all repos, or one) |
| `status [repo]` | Show description, categories, pull and star counts |
| `tags [repo]` | List tags with last update and size |
| `delete-tag <repo> <tag>` | Delete a tag |

Bash:

```bash
./scripts/dockerhub-update.sh                  # sync all
./scripts/dockerhub-update.sh status php8.2-fpm
./scripts/dockerhub-update.sh tags
```

PowerShell:

```powershell
.\scripts\dockerhub-update.ps1                  # sync all
.\scripts\dockerhub-update.ps1 status php8.2-fpm
.\scripts\dockerhub-update.ps1 tags
```

Both wrappers call `scripts/dockerhub_update.py` through `uv run`.

## Source and contributing

The Dockerfile, GitHub Actions workflow and maintenance scripts live at <https://github.com/yohannaftali/dockerhub-yohannaftali-php8-fpm>. Open an issue there to report a problem or request a PHP version.

## License

The Dockerfile in this repository is provided as-is. PHP is licensed under the PHP License; see the [official image](https://hub.docker.com/_/php) for details.
