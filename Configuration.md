# Configuration

podimo-rs reads its settings from environment variables when it starts. This page lists every setting it reads, grouped like [`.env.example`](https://github.com/midasvo/podimo-rs/blob/main/.env.example).

## How settings are read

- Set them as environment variables: `environment:` in Docker Compose, `-e` with `docker run`.
- Or put them in a file named `.env`. podimo-rs looks for it in its working directory and then in each parent directory, and uses the first one it finds. In the Docker image, the working directory is `/app`.
- An environment variable wins over the same setting in `.env`.
- If podimo-rs can't read a line in `.env`, it skips that line and every line after it, without a warning.
- Settings are read once, at startup. Restart podimo-rs after a change.

## Values

| Kind | Rules |
| --- | --- |
| On/off | `true`, `1`, `t`, `y` and `yes`, in any case, mean on. Anything else means off, including `on` and an empty value. This also goes for settings that are on by default. |
| Seconds | A whole number. Anything else, like `abc`, `-5` or `1e3`, is ignored without a warning, and the default is used. |
| Text | Used as written. An empty value counts as set: `PODIMO_HOSTNAME=` makes the form produce URLs without a host. For `HTTP_PROXY`, `SCRAPER_API`, `ZENROWS_API`, `PODIMO_EMAIL` and `PODIMO_PASSWORD`, an empty value counts as not set. |
| Checked at startup | `STREAM_FORMAT`, `PODIMO_REGION` and `PODIMO_LOCALE`. An unknown value stops podimo-rs with an error that lists the allowed values. Spaces around the value are fine. `STREAM_FORMAT` also accepts upper case; the other two don't. |

## Server

| Variable | Default | Type | What it does | Change it when |
| --- | --- | --- | --- | --- |
| `PODIMO_BIND_HOST` | `127.0.0.1:12104`. The Docker image sets `0.0.0.0:12104`. | IP address and port | The address podimo-rs listens on. It has to be an IP address: `localhost:12104` stops startup. | You run podimo-rs outside Docker and other machines need to reach it. Use `0.0.0.0:12104`, or `[::]:12104` for IPv6. |
| `PODIMO_HOSTNAME` | `localhost:12104` | Host name, with optional port | The address the web form puts in feed URLs. Feeds requested on this host name get episode links with `PODIMO_PROTOCOL`. It's also the fallback for episode links. | Your apps reach podimo-rs at another address, like `podimo.example.com`. |
| `PODIMO_PROTOCOL` | `http` | `http` or `https` | The scheme of the web form's feed URLs, and of episode links in feeds requested on `PODIMO_HOSTNAME`. | podimo-rs runs behind a reverse proxy with HTTPS. |
| `STREAM_LINKS_FROM_REQUEST` | `true` | On/off | When on, episode links use the address each feed was requested on. When off, they always use `PODIMO_PROTOCOL://PODIMO_HOSTNAME`. | Your reverse proxy replaces the `Host` header with an internal address. See [[Reverse Proxy]]. |

In Docker, change the port on the host side instead, for example `-p 8080:12104`. The image's health check always calls port 12104.

## Feeds

| Variable | Default | Type | What it does | Change it when |
| --- | --- | --- | --- | --- |
| `STREAM_FORMAT` | `m4a` | `m4a` or `mp3` | The file type that feeds link to for episodes that Podimo streams. Both types are always available; this setting picks the link. | An app or device can't play `.m4a`. See [[Stream Formats]]. |
| `PUBLIC_FEEDS` | `false` | On/off | When off, every feed contains `<itunes:block>Yes</itunes:block>`, which tells podcast directories not to list it. When on, that line is left out. | You want podcast directories to be allowed to list your feeds. |

`m4a` episodes are kept as files in the system temp directory for up to an hour: `TMPDIR` on Linux, or `/tmp` when that isn't set, as in the Docker image. [[Stream Formats]] explains how much space they take.

## Credentials

| Variable | Default | Type | What it does | Change it when |
| --- | --- | --- | --- | --- |
| `LOCAL_CREDENTIALS` | `false` | On/off | When on, every feed uses the account in `PODIMO_EMAIL` and `PODIMO_PASSWORD`, and feed URLs contain no login. | Only you can reach the instance, or you want the library. Read [[Security]] first. |
| `PODIMO_EMAIL` | Not set | Text | The email address of the Podimo account for `LOCAL_CREDENTIALS`. Without it, feed requests fail with 500. | You turn on `LOCAL_CREDENTIALS`. |
| `PODIMO_PASSWORD` | Not set | Text | The password of that account. Without it, feed requests fail with 500. | You turn on `LOCAL_CREDENTIALS`. |
| `PODIMO_REGION` | `nl` | One of the regions on the web form | The region that account logs in with: always for the library, and for feeds unless their URL has `region=`. | Your account isn't Dutch. |
| `PODIMO_LOCALE` | `nl-NL` | One of the locales on the web form | The locale that account logs in with: always for the library, and for feeds unless their URL has `locale=`. | You want another language. |

The regions are `nl`, `de`, `dk`, `es`, `latam`, `en`, `mx`, `no`, `fi` and `uk`. The locales are `nl-NL`, `de-DE`, `da-DK`, `es-ES`, `en-US`, `es-MX`, `no-NO`, `fi-FI` and `en-GB`.

## Cloudflare

Podimo often blocks requests from data centers. These settings send podimo-rs's requests through a proxy. Set at most one. [[Cloudflare and Proxies]] explains what each one sees.

| Variable | Default | Type | What it does | Change it when |
| --- | --- | --- | --- | --- |
| `HTTP_PROXY` | Not set | Proxy URL | Sends every HTTPS request podimo-rs makes through this proxy: Podimo API calls, the episode audio podimo-rs fetches, file-size checks and library downloads. Use `http://host:port`. A `socks5://` address is accepted but doesn't work. | Podimo blocks your server's IP address. |
| `SCRAPER_API` | Not set | API key | Sends Podimo API calls through ScraperAPI. Wins over `ZENROWS_API`. | Podimo blocks your server's IP address and you have a ScraperAPI account. |
| `ZENROWS_API` | Not set | API key | Sends Podimo API calls through ZenRows. | Podimo blocks your server's IP address and you have a ZenRows account. |

## Caching

| Variable | Default | Type | What it does | Change it when |
| --- | --- | --- | --- | --- |
| `CACHE_DIR` | `./cache`, relative to the working directory. `/app/cache` in the image. | Path | The folder for saved logins, episode lists, audiobook details, signed audiobook links and file sizes. Created when it's missing. | You want the cache on a volume, so it survives updates. |
| `STORE_TOKENS_ON_DISK` | `true` | On/off | Saves Podimo login tokens in `CACHE_DIR/tokens`, so they survive a restart. When off, tokens stay in memory, and every account logs in again after a restart. | You run an instance for other people. |
| `TOKEN_CACHE_TIME` | `432000` (5 days) | Seconds | How long podimo-rs reuses a login token before it logs in again. | Rarely. |
| `PODCAST_CACHE_TIME` | `21600` (6 hours) | Seconds | How long episode lists and audiobook details are reused. New episodes can take this long to show up. | You want new episodes sooner and accept more requests to Podimo. |
| `HEAD_CACHE_TIME` | `604800` (7 days) | Seconds | How long podimo-rs keeps the file size of an audiobook, and of an episode that Podimo links directly instead of streaming. | Rarely. |
| `AUDIOBOOK_AUDIO_CACHE_TIME` | `600` (10 minutes) | Seconds | How long a signed audiobook link is reused. Podimo's signed links expire, so keep this short. | Rarely. |

## Audiobook library

| Variable | Default | Type | What it does | Change it when |
| --- | --- | --- | --- | --- |
| `ENABLE_LIBRARY` | `false` | On/off | Turns on `/library`, which downloads audiobooks to `LIBRARY_DIR`. Needs `LOCAL_CREDENTIALS=true`. Without it, podimo-rs logs a warning and leaves the library off. | You want audiobooks as files. See [[Audiobooks and Audiobookshelf]]. |
| `LIBRARY_DIR` | `./library` | Path | The folder for downloaded books, as `<Author>/<Title>/`. Created at startup when the library is on. | You use the library in Docker: point it at a volume. |

## Other

| Variable | Default | Type | What it does | Change it when |
| --- | --- | --- | --- | --- |
| `BLOCK_LIST_FILE` | `./.block-list` | Path | The file with IDs to block (see below). Read at startup. A missing file blocks nothing. | You keep the block list somewhere else. |
| `DEBUG` | `false` | On/off | Prints the configuration at startup and sets the default log level to `debug`. The printout includes `PODIMO_EMAIL`. For the proxy settings it only says whether they're set. | You're troubleshooting. |
| `PODIMO_LOG_JSON` | `false` | On/off | Writes the log as JSON lines. | Your log collector expects JSON. |
| `RUST_LOG` | `info`, or `debug` with `DEBUG=true` | Log filter | Which log lines appear, for example `warn` or `debug`. Wins over the level that `DEBUG` sets. Not in `.env.example`. | You want fewer (`warn`) or more (`debug`) log lines. |

## For tests only

| Variable | Default | Type | What it does | Change it when |
| --- | --- | --- | --- | --- |
| `PODIMO_GRAPHQL_URL` | `https://podimo.com/graphql` | URL | The address of Podimo's API. Tests point it at a mock server. | Never, in normal use. |

## Block list

A block list takes feeds and episode links offline. A blocked request gets `410 Gone` with the text "Podcast is gone".

- Put one entry on each line. Only the first word of a line counts, so you can add a note after it.
- Lines that start with `#`, and empty lines, are skipped.
- An entry is a show or audiobook ID, an episode ID, or the random code in a feed URL (the part right after `?`). The code blocks only that one URL.
- Entries are checked against `/feed`, `/audiobook` and `/stream` requests. An entry matches when it appears anywhere in the request's path and query, after percent-decoding and ignoring case. Use complete IDs: a short entry can match more than you intend.
- Episode links don't contain the show's ID. To stop episode links that apps already have, list the episode IDs.
- podimo-rs checks for login details before it checks the block list, so a feed request without them still gets 401.
- The file is read at startup. Restart podimo-rs after you change it.

```text
# Block a show
de9b2081-9fc5-489f-b9d3-d744ed9cab20 Man man man, de podcast
# Block one feed URL
7a2db80970
```

In Docker, mount the file at `/app/.block-list`:

```yaml
    volumes:
      - ./cache:/app/cache
      - ./block-list:/app/.block-list:ro
```

## Log format

Each log line has a level, a time in UTC and a message:

```text
INFO | 2026-09-27T14:09:28Z | listening on 0.0.0.0:12104
```

With `PODIMO_LOG_JSON=true`, the same line looks like this:

```json
{"timestamp":"2026-09-27T14:09:28.306031Z","level":"INFO","fields":{"message":"listening on 0.0.0.0:12104"}}
```

## Next

- [[Security]] before you share an instance.
- [[Reverse Proxy]] for HTTPS and your own host name.
- [[Cloudflare and Proxies]] when Podimo blocks your server.
