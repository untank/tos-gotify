# Gotify for TOS 7 · Docker application

TOS 7 Docker application package for [Gotify](https://gotify.net/)
3.2.0 (package version `3.2.0-1`). App Center installs it through DockerEngine
and runs the upstream `gotify/server:3.2.0` image.

## What it does

Gotify is a self-hosted push notification server with a web UI and REST/WebSocket
APIs. It is useful for NAS alerts, scripts and home-lab notifications.

## Package

The submission archive contains exactly four files:

```text
gotify_<arch>.tar.gz
├── config.ini
├── gotify.lang
├── gotify.svg
└── docker-compose.yml
```

- `application_type`: `docker`
- `compose_project`: `gotify`
- `depend`: `["DockerEngine"]`
- Web UI: `x-app-meta.web` port `18082`, protocol `http`
- Web: host `18082` → container `8080`
- Data: `/Volume1/DockerAppData/gotify/data:/app/data`
- Container user: `1000:1000`

## Default login

Gotify creates a default `admin` user with password `admin`. Change it
immediately after the first login.

## Requirements

- TOS 7.1, x86_64 (`amd64`) or aarch64 (`arm64`)
- DockerEngine installed and enabled in App Center
- Host port `18082` free

## Build

```bash
./build.sh x86_64
# -> dist/gotify_x86_64.tar.gz

./build.sh aarch64
# -> dist/gotify_aarch64.tar.gz
```

`build.sh` validates the four-file archive, `config.ini`, 26-locale lang, SVG
icon, and compose rules (fixed image tag, non-root user, healthcheck, data
volume, `x-app-meta`, no privileged/host network).

## Install

Docker applications are installed by App Center from the online package; the
local `/app/install/manual` path does not support Docker applications. For
local functional validation:

```bash
cd <package-dir>
docker compose up -d
```

Then open `http://<NAS-IP>:18082`.

## Lifecycle

- App Center manages compose pull/create/start and uninstall.
- Docker applications do **not** support in-place upgrade; uninstall and
  reinstall.
- The data directory `/Volume1/DockerAppData/gotify/data` holds the SQLite
  database and must be kept.

## Validation

- x86_64: direct Docker Compose deployment on TOS `7.1.0498-beta`
  (Docker `29.4.0`, Compose `5.1.2`); container healthy, web UI reachable,
  non-root user.
- aarch64: built and statically validated; no ARM hardware install was
  performed.

## Notes

- Upstream license: **MIT**. Keep `LICENSE` and publish any packaging changes.
- For push delivery outside the LAN, use a reverse proxy with HTTPS; the app
  itself is HTTP.

## License

MIT. Upstream: <https://github.com/gotify/server>.
