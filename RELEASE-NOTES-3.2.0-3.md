# Gotify Notifications 3.2.0.3 for TOS 7

TOS 7 Docker application package (four files) for
[Gotify](https://github.com/gotify/server). Upstream Gotify remains **3.2.0**.

The display name is now **Gotify Notifications**, so the application can be
distinguished from other Gotify packages in the App Center.

## Changes

- Added a one-shot `gotify-init` container that creates the data directory and
  sets ownership and permissions before the app starts.
- Replaced the default `admin` / `admin` login with a random first-run
  administrator password. The password is stored in
  `DockerAppData/gotify/data/initial_admin_password` with mode `0600`.
- The data directory is mode `700`; the database, configuration and password
  file are mode `600`.
- Removed the opaque full-canvas background from the application icon.
- Added a privacy policy and license notices.
- Confirmed `relation: ["docker", "DockerEngine"]` is present.
- The app container remains `1000:1000`; no privileged mode.

## Assets

| Architecture | File | SHA-256 |
|---|---|---|
| x86_64 | `gotify_x86_64.tar.gz` | `d51fd3f0e419c5108382153ff13f0a167297317392f6840b213a6fe0e4f09676` |
| aarch64 | `gotify_aarch64.tar.gz` | `4dad3cba9d8090aed3d744f6987933621d653d233214fa6a3bb154de44614b4c` |

## Details

- Upstream image: `gotify/server:3.2.0` (`linux/amd64`, `linux/arm64`)
- `application_type`: `docker`; `compose_project`: `gotify`; `depend`: `["DockerEngine"]`
- `relation`: `["docker", "DockerEngine"]`
- Web UI: host `18082` → container `8080`, plain HTTP
- Containers: `gotify-init` (one-shot, exits) and `gotify` (UID 1000)
- Data: `/Volume1/DockerAppData/gotify/data` → `/app/data`
- First open: log in as `admin` with the password from
  `DockerAppData/gotify/data/initial_admin_password`, then change it.

## Validation

- x86_64: full lifecycle on a TOS 7.1 test environment with root-owned data
  directories (simulating App Center): the initializer exited 0, the container
  became healthy, the random admin password logged in with HTTP 200, the old
  `admin` / `admin` login was rejected with HTTP 401, the data directory was
  mode `700`, sensitive files were mode `600`, and stop/start and
  `down`/recreate retained the database and password.
- aarch64: build and static validation only; no ARM hardware was available.

## License

Upstream Gotify is licensed under the **MIT** License.
Source: <https://github.com/gotify/server>. This package distributes only the
TOS integration files and does not modify the upstream application.
