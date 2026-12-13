# Gotify Notifications Privacy Policy

Effective date: 2026-12-13

This privacy policy describes the TOS 7 application package **Gotify
Notifications** (`gotify`). It covers the integration files in this repository
and the container configuration they deploy. Gotify itself is an upstream
open-source project; its own documentation and privacy practices also apply.

## 1. Scope

The application package runs Gotify in a non-root container, with a one-shot
initializer that prepares the data directory and a random first-run password.
The package itself does not operate a remote service, does not create an
account, and does not send telemetry.

## 2. Data stored by the application

Gotify stores the following data in the application data directory on the NAS:

- the SQLite database (`gotify.db`) with users, applications, clients,
  messages and settings;
- the configuration file (`config.yml`);
- the first-run administrator password file
  (`initial_admin_password`).

The default data location is:

```text
/Volume1/DockerAppData/gotify/data
```

The data stays on the NAS. The package does not upload it to the publisher or
to TerraMaster.

## 3. Retention

Data is retained until the user deletes it. The application does not apply an
automatic retention period and does not create backups outside the data
directory. Backups are the user's responsibility.

## 4. User rights and deletion channel

The user can:

- view and manage users, applications, clients and messages through the
  Gotify web UI;
- delete messages and clients through the web UI;
- correct or delete data by editing the data directory;
- delete all application data by removing
  `/Volume1/DockerAppData/gotify/data`, or by uninstalling the application with
  the data-removal option.

To request information about this policy, open an issue at:

<https://github.com/untank/tos-gotify/issues>

## 5. Security measures

- The app container runs as UID/GID `1000:1000`, not as root.
- The one-shot initializer runs with only `CHOWN`, `FOWNER` and
  `DAC_OVERRIDE`, then exits.
- The data directory is mode `700`; the database, configuration and initial
  password file are mode `600`.
- A random administrator password is generated on first start and stored in
  `DockerAppData/gotify/data/initial_admin_password` with mode `0600`.
- The web UI is plain HTTP on host port `18082`. Use a TLS-terminating reverse
  proxy before exposing it to untrusted networks, and use the application on a
  trusted LAN.
- The user is responsible for user accounts, application and client tokens,
  and any reverse proxy or network configuration.

## 6. Third-party services and API disclosure

The package does not call third-party APIs by default and does not send
telemetry. The following interactions can occur when the user uses Gotify
features:

| Service | When it is contacted | Data involved |
|---|---|---|
| Docker Hub (`registry-1.docker.io`) | Container image pull or update | Standard registry request metadata |
| User-configured push clients | A client connects to the Gotify server | Messages and tokens defined by the user |
| User-configured reverse proxy | The user publishes the web UI or API | Requests between the client and the proxy |

No data is sent to the publisher. Gotify core does not include telemetry.

## 7. Data sharing

The package does not sell, rent, or share application data. Data is shared only
when the user configures a client, reverse proxy or other integration.

## 8. Changes to this policy

Material changes will be published in this repository and noted in the
application release notes.

## 9. License notices and attribution

- Gotify is licensed under the MIT License.
  Source: <https://github.com/gotify/server>
- The TOS integration files in this repository are licensed under the MIT
  License. See `LICENSE`.
- The container image includes Alpine Linux packages and other third-party
  components under their respective licenses.
- Gotify and the Gotify logo are trademarks of their respective owners. This
  package is an independent integration.

## 10. Contact

Publisher: Lesmor

Issues and privacy questions:

<https://github.com/untank/tos-gotify/issues>
