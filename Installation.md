# Installation

This page gets podimo-rs running in Docker, up to the point where you can open its web form. It also covers image tags, updating and building from source.

**You need:**

- Docker. For the Compose steps, also the Docker Compose plugin.
- A folder where podimo-rs can keep its cache.

## Run it with Docker Compose

1. Create a folder for podimo-rs. In it, create a file named `compose.yaml`:

   ```yaml
   services:
     podimo:
       image: ghcr.io/midasvo/podimo-rs:latest
       container_name: podimo
       restart: unless-stopped
       ports:
         - "12104:12104"
       environment:
         PODIMO_BIND_HOST: 0.0.0.0:12104
         CACHE_DIR: /app/cache
       volumes:
         - ./cache:/app/cache
   ```

2. Start it from that folder:

   ```bash
   docker compose up -d
   ```

3. Open <http://localhost:12104>. You see the web form. If Docker runs on another machine, such as a NAS, use that machine's address instead of `localhost`.

The `cache` folder keeps logins and episode lists, so they survive restarts and updates.

## Run it with docker run

If you don't use Compose, this starts the same container:

```bash
docker run -d --name podimo --restart unless-stopped \
  -p 12104:12104 \
  -e PODIMO_BIND_HOST=0.0.0.0:12104 \
  -e CACHE_DIR=/app/cache \
  -v "$PWD/cache:/app/cache" \
  ghcr.io/midasvo/podimo-rs:latest
```

## Check that it runs

Open <http://localhost:12104/healthz>. It shows `{"status":"ok"}`. From a terminal:

```bash
curl http://localhost:12104/healthz
```

In Windows PowerShell, type `curl.exe` instead of `curl`.

The image has a Docker health check that calls the same address every 30 seconds, so `docker ps` shows whether the container is healthy.

The log starts with two lines like these:

```bash
docker logs podimo
```

```text
INFO | 2026-09-27T14:09:28Z | episode conversion via ffmpeg version …
INFO | 2026-09-27T14:09:28Z | listening on 0.0.0.0:12104
```

## Use it from other devices

The web form puts `http://localhost:12104` in every feed URL. That address only works on the machine that runs podimo-rs. To use your feeds on your phone:

- **On your home network:** set `PODIMO_HOSTNAME` to the address your phone uses. Over plain HTTP, your Podimo password crosses your network unencrypted; see [[Security]].
- **From anywhere:** put podimo-rs behind a reverse proxy with HTTPS. See [[Reverse Proxy]].

For the home network, add `PODIMO_HOSTNAME` under `environment:` in `compose.yaml`, with the address and port of the machine that runs podimo-rs:

```yaml
    environment:
      PODIMO_BIND_HOST: 0.0.0.0:12104
      PODIMO_HOSTNAME: 192.168.1.10:12104
      CACHE_DIR: /app/cache
```

Then apply the change:

```bash
docker compose up -d
```

Feed URLs that you create after that use the new address.

## Image tags

Images are published to `ghcr.io/midasvo/podimo-rs` for linux/amd64 and linux/arm64.

| Tag | What you get |
| --- | --- |
| `latest` | The newest build of the `main` branch. It changes with every push to `main`. |
| `main` | The same image as `latest`. |
| `1.2.0` | Release 1.2.0 and nothing newer. |
| `1.2` | The newest 1.2.x release. |

Release tags have no `v` in front, and there is no tag with only the major version, like `1`.

`latest` is ahead of release 1.2.0. See "From 1.2.0 to latest" below.

## Updating

With Compose, run this in the folder with `compose.yaml`:

```bash
docker compose pull
docker compose up -d
```

With `docker run`, pull the new image and remove the old container:

```bash
docker pull ghcr.io/midasvo/podimo-rs:latest
docker rm -f podimo
```

Then start it again with the same `docker run` command as before. The `cache` folder stays as it is.

To stay on a release instead of `latest`, use its tag, for example `ghcr.io/midasvo/podimo-rs:1.2.0`.

### From 1.2.0 to latest

These are the changes on `latest` that you notice:

- **The cache format changed.** podimo-rs now keeps its cache as JSON files in `cache/tokens`, `cache/podcasts`, `cache/audiobook_meta`, `cache/audiobook_audio` and `cache/head`. On its first start it deletes the `.bin` files that 1.2.0 left in the old `cache/*_cache` folders, and logs a line like `removed 12 bincode files from /app/cache/tokens_cache` for each folder. Folders that are empty afterwards are removed. Other files stay.
- **Each login and each feed is fetched from Podimo once more** after the update, because the old cache isn't read.
- **Episode lists and audiobook details now survive a restart.** 1.2.0 fetched them again after every restart.

If you go back to 1.2.0, it doesn't read the new files and starts with an empty cache.

The other changes since 1.2.0 are dependency updates.

## Build from source

You need Rust 1.88 or newer. To serve episodes, ffmpeg has to be on your `PATH`.

```bash
git clone https://github.com/midasvo/podimo-rs.git
cd podimo-rs
cargo build --release --locked
./target/release/podimo-rs
```

It listens on `127.0.0.1:12104`. It reads settings from environment variables and from a `.env` file; see [[Configuration]].

To build a Docker image from the source instead:

```bash
docker build -t podimo-rs .
```

## Next

[[Getting Started]]: create your first feed.
