# Stream Formats

Podimo streams episodes as HLS: a playlist of short audio segments, which podcast apps can't download as one file. podimo-rs fetches the segments and serves each such episode as a single file. `STREAM_FORMAT` picks the file type that feeds link to.

## m4a or mp3

**`m4a`** is the default.

- Podimo's own AAC audio, copied into an MP4 file without re-encoding.
- The same quality as the highest-bitrate stream Podimo offers.
- Hardly any CPU: ffmpeg only repackages the audio.
- The file carries its exact length.
- Content type `audio/x-m4a`.

**`mp3`** is for apps and devices that can't play `.m4a`.

- The audio is re-encoded to MP3 at 128 kbps, with a constant bitrate.
- Lower quality than `m4a`, because of the re-encoding.
- ffmpeg re-encodes every download, which takes far more CPU than `m4a`. At most 4 MP3 downloads run at the same time; more requests wait for a free slot.
- Content type `audio/mpeg`.

Both formats are always available. The same episode link works with `.m4a` and with `.mp3` at the end; `STREAM_FORMAT` only decides which one the feed contains. Extensions are case-sensitive: `.MP3` gives 404.

Episodes that Podimo links directly instead of streaming are left alone: the feed points to Podimo's file.

## How a download works

1. Your app requests `/stream/<token>/<episode ID>.m4a`. The token is Podimo's signed playlist link.
2. podimo-rs checks the link, fetches the playlist and picks the version with the highest bitrate.
3. It fetches the segments in order, up to 4 ahead. Each segment gets up to 3 tries of 20 seconds, with a pause of 1 and then 2 seconds between tries.
4. It takes the AAC audio out of each segment and pipes it through ffmpeg, which writes `m4a` or `mp3`. The result goes to your app while it's being made.

## What your app notices

- **No size up front.** The feed lists the length of a streamed episode as 0, and downloads come without a `Content-Length`. A `HEAD` request returns the headers without starting ffmpeg.
- **No ranges.** podimo-rs ignores `Range` requests. Every download starts at the beginning and runs to the end, so an app can't resume a broken download or jump ahead before it has the audio.
- **Caching.** A successful download carries `Cache-Control: max-age=900`.

## When a download fails

If podimo-rs can't fetch a segment after 3 tries, or ffmpeg fails, it ends the download with an error instead of finishing it normally. Your app sees a failed or incomplete download, not a shorter file that looks complete. The log shows `stream <episode ID> aborted: …`.

Clients that read slowly, or pause for longer than about 20 seconds, can have their download cut off ([#27](https://github.com/midasvo/podimo-rs/issues/27)). When a client disconnects, podimo-rs stops ffmpeg and the segment downloads.

Errors before the audio starts return a status code instead:

| Status | Cause |
| --- | --- |
| 400 | The link is malformed, doesn't point to a Podimo playlist, or has an invalid episode ID. |
| 404 | The link doesn't end in `.m4a` or `.mp3`. |
| 503 "Upstream temporarily unavailable, please retry" | The playlist can't be fetched, or uses a format podimo-rs doesn't support. |
| 500 "Something went wrong while fetching the podcasts" | ffmpeg can't start, for example because it isn't installed. |

## ffmpeg

podimo-rs needs `ffmpeg` on its `PATH` to serve streamed episodes. The Docker image includes it. At startup the log shows either:

```text
INFO | 2026-09-27T14:09:28Z | episode conversion via ffmpeg version …
```

or, when it's missing:

```text
WARN | 2026-09-27T14:24:18Z | ffmpeg not found (…); HLS episodes can't be served
```

podimo-rs still starts without ffmpeg, but downloads of streamed episodes fail.

## Older links

Feeds from older versions linked to `/stream/<episode ID>.aac?src=<playlist>`. Those links still work. They return the raw AAC audio (`audio/aac`) without ffmpeg.

## Next

- [[Configuration]] to set `STREAM_FORMAT`.
- [[How It Works]] for the whole request flow.
