# Gotify 3.2.0-2 for TOS 7

TOS 7 Docker application package (four files) for [Gotify](https://github.com/gotify/server).

Documentation revision: expanded the app-center descriptions with the push
API, WebSocket delivery, multi-user and plugin features, rewrote the important
notes, and updated the publisher to `Lesmor`. The upstream image and features
are unchanged.

## Assets

| Architecture | File | SHA-256 |
|---|---|---|
| x86_64 | `gotify_x86_64.tar.gz` | `2e87f4ae16a305ac34b4b22d7eb568a53ba76491f8343213b0fea872402605cc` |
| aarch64 | `gotify_aarch64.tar.gz` | `7f2ebd56adbeb46de889d4964560a82ee8d3f3d184f99e21d268d4e7b0ccc8cc` |

## Details

- Upstream image: `gotify/server:3.2.0` (`linux/amd64`, `linux/arm64`)
- `application_type`: `docker`; `compose_project`: `gotify`; `depend`: `["DockerEngine"]`
- Web UI: host `18082` → container `8080`
- Container user: `1000:1000` (non-root)
- Data: `/Volume1/DockerAppData/gotify/data` → `/app/data` (SQLite)
- Default login: `admin` / `admin`; change it immediately after first login.

## Validation

- x86_64: TOS 7.1.0498-beta, App Center 1.1.0012. Direct `docker compose`
  validation with the package above: cold start and restart both healthy, web
  UI HTTP 200, process running as UID 1000, and the existing data directory was
  mounted and persisted.
- aarch64: build and static validation only; no ARM hardware was available.

## License

Upstream Gotify is licensed under **MIT**. Source:
<https://github.com/gotify/server>. This package distributes only the TOS
integration files and does not modify the upstream application.
