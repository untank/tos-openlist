# OpenList for TOS 7 · Docker application

TOS 7 Docker application package for [OpenList](https://github.com/OpenListTeam/OpenList)
(package version `4.2.10-2`). App Center installs it through DockerEngine and
runs the upstream `openlistteam/openlist:v4.2.10` image.

OpenList is a multi-storage file listing and sharing program (an actively
maintained community fork of AList). It can mount local/NAS folders and many
cloud drives, and provides a browser UI for browsing, uploading, downloading,
previewing and sharing files, plus WebDAV, offline downloads, multi-user and
permission management.

## Package

```text
openlist_<arch>.tar.gz
├── config.ini
├── openlist.lang
├── openlist.svg
└── docker-compose.yml
```

- `application_type`: `docker`
- `compose_project`: `openlist`
- `depend`: `["DockerEngine"]`
- Web UI: `x-app-meta.web` port `18090`, protocol `http`
- Web: host `18090` → container `5244`
- Data: `/Volume1/DockerAppData/openlist/data` → `/opt/openlist/data`
- Container user: `1001:1001` (non-root)

## Requirements

- TOS 7.1, x86_64 (`amd64`) or aarch64 (`arm64`)
- DockerEngine installed and enabled in App Center
- Host port `18090` free

## First start

The container runs as UID/GID `1001` and checks that
`/opt/openlist/data` is writable before starting. Make sure the host data
directory exists and is writable by `1001:1001`:

```bash
sudo mkdir -p /Volume1/DockerAppData/openlist/data
sudo chown -R 1001:1001 /Volume1/DockerAppData/openlist/data
```

No default administrator password is shipped. On the first visit the web UI
opens a setup wizard and asks you to create the administrator account and
password. Alternatively, set `OPENLIST_ADMIN_PASSWORD` before the first start
to create the `admin` account automatically.

## Build

```bash
./build.sh x86_64
./build.sh aarch64
```

## Install

Docker applications are installed by App Center from the online package; the
local `/app/install/manual` path does not support Docker applications. For
local functional validation, extract the package and run `docker compose up -d`.

## Validation

- x86_64: validated on TOS 7.1.0498-beta / App Center 1.1.0012 with the final
  package SHA-256; cold start and restart both healthy, web UI returns HTTP 200,
  process runs as UID 1001, and the data directory is writable.
- aarch64: build and static validation only; no ARM hardware was available.

## Notes

- Port `5245` (a second service port exposed by the image) is not published by
  this package; only the web UI on `5244` is exposed.
- The UI is plain HTTP. Put it behind a TLS-terminating reverse proxy before
  exposing it to the internet.
- Keep the data directory out of the container and back it up; it contains the
  configuration, SQLite database and any local storage metadata.

## License

Upstream OpenList is licensed under **AGPL-3.0**. The full license text is in
`LICENSE`; the corresponding source is
<https://github.com/OpenListTeam/OpenList>. This repository distributes only
the TOS integration files (compose/config metadata) and does not modify the
upstream application.
