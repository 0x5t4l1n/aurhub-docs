# Docker

The container is a **read-only catalog browser**. It cannot install, remove or update packages on any
host. Use the [native install](native.md) to manage a real system.

Supported platform: `linux/amd64`.

## Run it

```bash
docker run --rm -p 127.0.0.1:8000:8000 ghcr.io/0x5t4l1n/aurhub:latest
```

Open <http://localhost:8000>. This example uses disposable storage.

## Keep a cache with Compose

From a clone of the repository:

```bash
docker compose up -d
```

The Compose file publishes port 8000 on loopback only, drops all capabilities, sets
`no-new-privileges`, runs the root filesystem read-only, and stores the SQLite cache in a named volume.

```yaml
services:
  aurhub:
    image: ghcr.io/0x5t4l1n/aurhub:latest
    platform: linux/amd64
    ports:
      - "127.0.0.1:8000:8000"
    environment:
      ARCHSTORE_MODE: container
      ARCHSTORE_DATA_DIR: /data
    volumes:
      - aurhub-data:/data
    read_only: true
    cap_drop: [ALL]
    security_opt:
      - no-new-privileges:true
    restart: unless-stopped
volumes:
  aurhub-data:
```

## Environment variables

| Variable | Purpose |
|---|---|
| `ARCHSTORE_MODE` | The image sets this to `container`. Leave it unset for native development |
| `ARCHSTORE_DATA_DIR` | SQLite directory in the container. Default `/data`. It must be writable by UID/GID 10001 |

## Safety notes

- Keep the `127.0.0.1` binding for personal use. **The API has no authentication.**
- The container needs outbound HTTPS to `archlinux.org` and `aur.archlinux.org`.
- Do not mount the host filesystem, the Pacman database, an administration socket or the Docker socket.
- The image runs as the non-root user `10001:10001` and has a health check on `/api/health`.

## Pulling the image

Images are published to GitHub Container Registry. Tags: `latest`, `sha-<full-commit>`, and `vX.Y.Z`
for release tags. If an anonymous pull is denied, the package visibility must be set to public in the
package settings.

## Build it yourself

```bash
docker build --platform linux/amd64 -t aurhub:local .
bash .github/scripts/smoke-container.sh aurhub:local
```
