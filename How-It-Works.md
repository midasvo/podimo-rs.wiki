# How It Works

This page explains what happens inside podimo-rs, for self-hosters and contributors. For the code itself, see the maintainer's code map, [CLAUDE.md](https://github.com/midasvo/podimo-rs/blob/main/CLAUDE.md).

## The request flow

```mermaid
sequenceDiagram
    participant App as Podcast app
    participant P as podimo-rs
    participant API as Podimo API
    participant CDN as Podimo media servers
    App->>P: GET /feed/ID.xml with a Basic login
    P->>P: Check login, ID, region, locale and block list
    opt No saved token for this login
        P->>API: Log in with 3 GraphQL calls
    end
    opt Episode list not cached for this account
        P->>API: Episodes, 100 per page, newest first
    end
    opt Episodes that Podimo links directly
        P->>CDN: HEAD request for the file size
    end
    P-->>App: RSS feed, streamed episodes link to /stream/
    App->>P: GET /stream/TOKEN/EPISODE.m4a
    alt m4a file not prepared yet
        P->>CDN: Playlist, then all segments, 8 at a time
        P->>P: MPEG-TS to AAC, then ffmpeg to an MP4 file
    end
    P-->>App: The file, with its size and Range support
```

An `.mp3` link takes a different path at the end: podimo-rs fetches the segments up to 4 ahead and streams ffmpeg's MP3 output while it's being made.

## Logging in

1. podimo-rs takes the login from the request's HTTP Basic header. The username is `email,region,locale`. With fewer or more than three parts, it uses the first part as the email address, with region `nl` and locale `nl-NL`. With `LOCAL_CREDENTIALS=true`, the login comes from `PODIMO_EMAIL` and `PODIMO_PASSWORD`, and region and locale from the query string or from `PODIMO_REGION` and `PODIMO_LOCALE`.
2. It checks, in this order: that there is a login, the ID format, the region, the locale, the block list and the email format. A failed check ends the request before Podimo is contacted: 401 for a missing login or an invalid email address, 400 for a bad ID, region or locale, and 410 for the block list.
3. It looks up a saved token for this login, stored under the SHA-256 hash of `email~password`. Without one, it logs in with three GraphQL calls to Podimo's API: a pre-registration token, an onboarding ID and the login itself. The requests carry headers like those of Podimo's Android app. When Podimo rejects the email address or password, the answer is 401.
4. When a later query with a saved token fails for another reason than "not found", podimo-rs deletes that token, so the next request logs in again.

## Building a feed

- **Episode list.** podimo-rs asks for the show's episodes, newest first, in pages of 100, until a page comes back short. With `?limit=N`, it stops after the pages it needs for N episodes. The result is cached per account: a complete list serves every limit, and a partial list serves limits that fit in the same number of pages.
- **Streamed episodes.** Their enclosure points to `/stream/<token>/<episode ID>.m4a` or `.mp3`, with length 0. The token is Podimo's signed playlist link in unpadded base64url, so the link ends in a plain file name. The address in front of it comes from the feed request; see [[Reverse Proxy]].
- **Directly linked episodes.** Their enclosure points to Podimo's file. podimo-rs checks the file's size and type with a HEAD request, up to 10 at a time. Only successful answers are cached. A server error is retried like a timeout; after an error status, the episode gets length 0; and when every try fails, a size that has expired is used if there is one.
- **Episodes without audio** are left out.
- **Dates** are converted to the RFC 822 format that RSS uses. Characters that XML doesn't allow are removed.
- **Images.** Image links that don't end in `.jpg` or `.png` get `#.jpg` added. Apps don't send that part when they fetch the image.
- **The channel** gets the show's title, description, language (Podimo's, or else the locale), image and author, and `<itunes:block>Yes</itunes:block>` unless `PUBLIC_FEEDS=true`.
- **Audiobooks.** podimo-rs fetches the book's details and its signed audio link at the same time, and builds a feed with one item that links straight to the audio.

## From HLS to one file

Podimo's episode audio is a signed master playlist (`.m3u8`) with several bitrate versions, each made of short MPEG-TS segments with AAC audio.

1. podimo-rs checks that the playlist link is `https`, on a host that ends in `.podimo.com`, and ends in `.m3u8`. The versions and segments listed in the playlists, and any redirect, have to be `https` on such a host too.
2. It picks the version with the highest bitrate and lists its segments.
3. It fetches the segments, each in its own task, and takes the AAC audio out of the MPEG-TS packets.
4. It pipes the AAC through ffmpeg on stdin.
   - For `.m4a`, ffmpeg writes an MP4 file with its index at the front. The file is kept for an hour after its last download, 2 GB in total at most, and served from disk. It's stored under a hash of the playlist's host and path, so every link to the same episode shares it, and concurrent requests share one preparation.
   - For `.mp3`, ffmpeg's output is streamed to the client while it's being made. If anything fails after that, the response ends with an error. When the client disconnects, podimo-rs stops ffmpeg.

The ffmpeg output settings:

| Format | ffmpeg arguments |
| --- | --- |
| `m4a` | `-c:a copy -bsf:a aac_adtstoasc -movflags +faststart -f mp4`, to a file |
| `mp3` | `-c:a libmp3lame -b:a 128k -compression_level 7 -f mp3`, to stdout |

At most 16 downloads run at once, 4 of them as MP3. A request waits up to 10 seconds for a slot, then gets 503 with `Retry-After: 30`. Encrypted playlists and playlists with fragmented MP4 segments aren't supported; they return 503. [[Stream Formats]] has more.

## Caches

| Cache | Holds | Key | Kept for | Folder in `CACHE_DIR` |
| --- | --- | --- | --- | --- |
| `tokens` | Podimo login tokens | SHA-256 of `email~password` | `TOKEN_CACHE_TIME`, 5 days | `tokens`, unless `STORE_TOKENS_ON_DISK=false` |
| `podcasts` | Show details and episode lists | Account, show ID and `all` or the number of pages | `PODCAST_CACHE_TIME`, 6 hours | `podcasts` |
| `audiobook_meta` | Audiobook details | Account and audiobook ID | `PODCAST_CACHE_TIME`, 6 hours | `audiobook_meta` |
| `audiobook_audio` | Signed audiobook links | Account and audiobook ID | `AUDIOBOOK_AUDIO_CACHE_TIME`, 10 minutes | `audiobook_audio` |
| `head` | File size and type of directly linked files | Episode ID, or `audiobook__<ID>` | `HEAD_CACHE_TIME`, 7 days | `head` |

- Each entry is a JSON file, `<key>.json`, holding `{"expiry": <unix seconds>, "value": …}`. The account part of a key is the same hash as the token's.
- Entries are kept in memory too, up to 10,000 per cache. After a restart, they're read from disk when they're first needed.
- Expired files stay on disk until the same key is written again.
- Prepared `.m4a` files aren't in `CACHE_DIR`. They live in a `podimo-episodes-…` folder in the system temp directory.

## HTTP caching and CORS

- Successful `GET` and `HEAD` responses under `/feed/`, `/audiobook/` and `/stream/` carry `Cache-Control: max-age=900`. Everything else, the web pages included, carries `no-store`.
- All `GET` and `HEAD` responses under `/feed/`, `/audiobook/` and `/stream/`, errors included, carry `Access-Control-Allow-Origin: *` and `Access-Control-Allow-Methods: GET, HEAD`.

## Timeouts

| Request | Time limit | Tries |
| --- | --- | --- |
| Podimo API call | 30 seconds | 1 |
| File-size check (HEAD) | 10 seconds | 3, with pauses of 1 and 2 seconds |
| Playlist | 20 seconds | 1 |
| Segment | 20 seconds | 3, with pauses of 1 and 2 seconds |
| Waiting for a download slot | 10 seconds | 1 |
| Library: cover | 60 seconds | 1 |
| Library: audio | 4 hours | 1 |

## Routes

| Route | Purpose |
| --- | --- |
| `GET /`, `POST /` | The web form that builds feed URLs |
| `GET /feed/<ID>.xml` | A show's feed. `?limit=N` keeps the newest N episodes. |
| `GET /audiobook/<ID>.xml` | An audiobook as a feed with one item |
| `GET /stream/<token>/<episode ID>.m4a` or `.mp3` | Episode audio |
| `GET /stream/<episode ID>.aac?src=…` | Episode audio for links from older versions |
| `GET /library`, `POST /library/add`, `POST /library/<ID>/retry`, `POST /library/<ID>/remove`, `GET /library/<ID>/audio.mp3`, `GET /library/<ID>/cover.jpg` | The audiobook library |
| `GET /setup`, `POST /setup/test-path` | Library diagnostics. The path check needs `LOCAL_CREDENTIALS=true`. |
| `GET /healthz` | Health check. Answers `{"status":"ok"}`. |

## Next

- [[Contributing]] to work on the code.
- [CLAUDE.md](https://github.com/midasvo/podimo-rs/blob/main/CLAUDE.md) for the code map.
