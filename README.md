# Gotify Notifications for TOS 7 · Docker application

TOS 7 Docker application package for [Gotify](https://gotify.net/) 3.2.0
(package version `3.2.0.3`, display name **Gotify Notifications**). App Center
installs it through DockerEngine and runs the upstream
`gotify/server:3.2.0` image.

## What it does

Gotify is a self-hosted push notification server with a web UI and
REST/WebSocket APIs. It is useful for NAS alerts, scripts and home-lab
notifications.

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
- `relation`: `["docker", "DockerEngine"]`
- Web UI: `x-app-meta.web` port `18082`, protocol `http`
- Web: host `18082` → container `8080`
- Data: `/Volume1/DockerAppData/gotify/data:/app/data`
- The app container runs as `1000:1000`; a one-shot initializer prepares the
  data directory and the first-run password.

## First start and login

The one-shot `gotify-init` container creates the data directory, sets
ownership and permissions, and generates a random administrator password when
no database exists. The password is written to:

```text
DockerAppData/gotify/data/initial_admin_password
```

with mode `0600`. Log in as `admin` with that password and change it after the
first login. The previous default `admin` / `admin` login no longer works.

## Security

- The app container runs as UID/GID `1000:1000`, not as root.
- The data directory is mode `700`; the database, configuration and initial
  password file are mode `600`.
- The one-shot initializer runs with only `CHOWN`, `FOWNER` and
  `DAC_OVERRIDE`, then exits.
- The web UI is plain HTTP on port `18082`. Use a TLS-terminating reverse proxy
  before exposing it to the internet, and use the application on a trusted
  LAN.
- See [PRIVACY.md](PRIVACY.md) for data storage, retention, user rights,
  third-party services and the deletion channel.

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
icon, and compose rules (fixed image tag, non-root users, healthchecks, data
volume, `x-app-meta`, no privileged/host network, `relation`).

## Install

Docker applications are installed by App Center from the online package. For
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

- x86_64: full lifecycle validation with the final package on a TOS 7.1 test
  environment and root-owned data directories (simulating App Center):
  initializer exited 0, the container became healthy, the random admin
  password logged in successfully (HTTP 200), the old `admin` / `admin` login
  was rejected (HTTP 401), the data directory was mode `700`, sensitive files
  were mode `600`, and stop/start and `down`/recreate retained the database and
  password.
- aarch64: built and statically validated; no ARM hardware install was
  performed.

## License

MIT. Upstream: <https://github.com/gotify/server>.
