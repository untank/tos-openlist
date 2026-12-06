# OpenList 4.2.10-2 for TOS 7

TOS 7 Docker application package (four files) for [OpenList](https://github.com/OpenListTeam/OpenList),
an actively maintained community fork of AList with multi-storage support.

This revision expands the app-center descriptions and keeps `release_note`
inside the platform's 255-character field limit.

## Assets

| Architecture | File | SHA-256 |
|---|---|---|
| x86_64 | `openlist_x86_64.tar.gz` | `2a357dc0c55cb2cd7e4a5dc6fd33393eb53c56e1dafdd0fdbb6e748a59ef75cf` |
| aarch64 | `openlist_aarch64.tar.gz` | `ba5060c7e70be645e92393c9a7b323d6b9190c649aabc6d40b4bbdb6ff02c2e6` |

## Details

- Upstream image: `openlistteam/openlist:v4.2.10` (`linux/amd64`, `linux/arm64`)
- `application_type`: `docker`; `compose_project`: `openlist`; `depend`: `["DockerEngine"]`
- Web UI: host port `18090` → container `5244`
- Container user: `1001:1001` (non-root, the upstream image's `openlist` user)
- Data: `/Volume1/DockerAppData/openlist/data` → `/opt/openlist/data`
- Supports multi-storage mounts, WebDAV, file preview and sharing, offline
  downloads, and multi-user permissions.

## First start

The first visit opens a setup wizard to create the administrator account. No
default password is shipped. The data directory must be writable by
`1001:1001`:

```bash
sudo mkdir -p /Volume1/DockerAppData/openlist/data
sudo chown -R 1001:1001 /Volume1/DockerAppData/openlist/data
```

## Validation

- x86_64: TOS 7.1.0498-beta, App Center 1.1.0012. Direct `docker compose`
  validation with the package above: cold start and restart both healthy, web
  UI HTTP 200, process running as UID 1001, data files created under
  `/opt/openlist/data`.
- aarch64: build and static validation only; no ARM hardware was available.

## License

Upstream OpenList is licensed under **AGPL-3.0**. Source:
<https://github.com/OpenListTeam/OpenList>. This package distributes only the
TOS integration files and does not modify the upstream application.
