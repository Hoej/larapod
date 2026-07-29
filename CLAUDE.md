# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

`hoej/larapod` is a Composer package that provides a lightweight Docker environment for Laravel projects. It is **not** a Laravel application and contains almost no PHP code — it ships two things:

1. `src/bin/pod` — a Bash CLI, exposed as `vendor/bin/pod` via the `bin` key in `composer.json`.
2. `src/runtimes/php8{1,2,3}/` — Docker build contexts for the single-container app runtime image (nginx + php-fpm + supervisor in one Alpine image).

It is installed as a dev dependency into a *consuming* Laravel project (`composer require hoej/larapod --dev`), and all commands are run from that project's root, not from this repository.

## Commands

There is nothing to build or run inside this repo itself. `composer.json` declares a `test` script (`vendor/bin/phpunit`) and PSR-4 autoloading for `Hoej\Larapod\` / `Hoej\Larapod\Tests\`, but there is no `tests/` directory and no PHP classes (`src/Larapod.php` was deleted in `90cc312`) — so `composer test` has nothing to execute. Verification is manual: install the package into a Laravel project and exercise `vendor/bin/pod`.

Building a runtime image locally (the same command `pod start` issues):

```bash
docker build -f src/runtimes/php83/Dockerfile -t hoejdk/larapod:php83 src/runtimes/php83/
```

Releasing: push a `vX.Y.Z` tag — that is the only trigger for the CI workflow. Also bump `VERSION` at the top of `src/bin/pod` (currently `1.4.0`, which has drifted well behind the latest tag).

## Architecture

### The `pod` CLI (`src/bin/pod`)

Single-file Bash dispatcher. Flow on every invocation:

1. Source `./.env`, then `./.env.pod` (from the consuming project's CWD; `.env.pod` wins).
2. Export defaults for the variables the project's `docker-compose.yml` interpolates: `APP_NAME`, `DB_PASSWORD`, `WEBSERVER_PORT`, `NODE_PORT`, `DB_PORT`, `REDIS_PORT`, `MINIO_CONSOLE_PORT`, `MINIO_API_PORT`.
3. Dispatch the subcommand to `docker compose exec` against a hardcoded container name — `app` for php/artisan/composer/test/pest/pint/phpstan/tinker, `node` for npm/node. No args at all → `docker compose ps`.

Two things to keep in mind when editing it:

- **This repo does not ship a `docker-compose.yml`.** The `$SRC` variable points at `vendor/hoej/larapod/src/docker-compose.yml`, but that file does not exist and never has; `$COMPOSE` is invoked without `-f`, so every command relies on a `docker-compose.yml` in the consuming project's root defining services named `app` and `node`.
- **`start` has side effects beyond `compose up`.** It appends `127.0.0.1 host.docker.internal` to `/etc/hosts` via `sudo tee` if absent (so the same host/port context resolves identically inside and outside the container — Xdebug depends on it), and it handles the extended-image case below.

### Extending the runtime image

If the consuming project has a `docker/Dockerfile`, `pod start` treats its `FROM` line as the image to use and, when that image is not in the Docker registry (`docker manifest inspect` fails), builds it locally from this package's runtime context. The tag encodes both the runtime directory and, optionally, the platform:

```
FROM hoejdk/larapod:php83                 -> builds src/runtimes/php83/, host platform
FROM hoejdk/larapod:php83-linux_arm64     -> builds src/runtimes/php83/ with DOCKER_DEFAULT_PLATFORM=linux/arm64
```

The part before the first `-` must match a directory name under `src/runtimes/`; the remainder has `_` rewritten to `/` for the platform. Passing `--build` to `pod start` forces a rebuild. Note the README's extend example still shows the old `hoej/pod:RUNTIME` image name, which does not match what CI publishes.

### Runtime images (`src/runtimes/php8*/`)

Each runtime is a self-contained copy: `Dockerfile`, `conf/` (nginx, php.ini, php-fpm, opcache, xdebug, supervisord), and `scripts/`. The image runs supervisord as PID 1 managing **php-fpm, nginx, `php artisan horizon`, and crond**; crond runs `scripts/artisan-schedule-run` (a `schedule:run` wrapper) via `/etc/periodic/1min` every minute. nginx serves `/var/www/public`, proxies `.php` over the unix socket `/var/run/php-fpm/php-fpm.sock`, and exposes `/health-check` returning `200`. Xdebug is compiled in with `client_host=host.docker.internal`. Opcache is parameterised by `PHP_OPCACHE_*` env vars with `PHP_OPCACHE_VALIDATE_TIMESTAMPS=0` by default — set it to `1` in the compose file for local development or code changes won't be picked up.

**The runtimes are copy-paste duplicates, and they have drifted.** There is no shared base or templating, so a change to `conf/` or the Dockerfile must be applied to every runtime you intend to support. Current known differences beyond the base image line: php83 has `intl`, `gd`, `zip`, and mysql/mariadb client packages that php82/php81 lack; php83 uses `memory_limit = 512M` (others 256M) and `xdebug.mode=debug,coverage` (others `debug` only); php83's horizon program has no `user=www-data`; php83's nginx has a leftover `server_name ~^(?!www\.).+;` regex from the reverted www-redirect work.

### CI (`.github/workflows/docker-image.yml`)

Triggers only on `v*` tags. **Builds php83 only** — the runtime is hardcoded (see the TODO at the top of the file), so php81/php82 images are never published by CI. Pushes `hoejdk/larapod:php83` and `hoejdk/larapod:php8.3-<tag>` for `linux/amd64` and `linux/arm64` using Buildx + QEMU, authenticating with the `DOCKERHUB_USERNAME` / `DOCKERHUB_TOKEN` secrets.

## Known bugs in `src/bin/pod`

Pre-existing and unrelated to any change you may be asked to make; do not "fix" them silently, but don't copy the patterns either:

- `tinker`: `$COMPOSE -f $SRCexec` — missing space, and `$SRC` doesn't exist.
- `node`: passes `--rm` to `docker compose exec`, which does not accept it.
- `npm`: expands `"${args[@]}"`, an array that is never defined.
- `--help` matches `-H` (not `-h`), and both `--help` and `--version` `exit 1`.

## Conventions

Per `CONTRIBUTING.md`: PSR-2 for PHP, SemVer, one pull request per feature, squashed/coherent commit history, and keep `README.md` in sync with behaviour changes.
