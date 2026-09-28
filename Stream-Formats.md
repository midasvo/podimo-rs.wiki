# Stream Formats

Podimo streams episodes as HLS: a playlist of short audio segments, which podcast apps can't download as one file. podimo-rs fetches the segments and serves each such episode as a single file. `STREAM_FORMAT` picks the file type that feeds link to.

## m4a or mp3

| | `m4a` (default) | `mp3` |
| --- | --- | --- |
| Audio | Podimo's own AAC audio, copied without re-encoding | Re-encoded to MP3 at 128 kbps, constant bitrate |
| Quality | The same as the highest-bitrate stream Podimo offers | Lower, because of the re-encoding |
| CPU | Hardly any: ffmpeg only repackages the audio | ffmpeg re-encodes every download |
| When the download starts | After podimo-rs has fetched the whole episode | Right away, while ffmpeg encodes |
| Size known up front | Yes | No |
| Seeking and resuming (`Range`) | Yes | No |
| Kept on the server afterwards | Up to an hour | No |
| Content type | `audio/x-m4a` | `audio/mpeg` |

Use `mp3` if an app or device can't play `.m4a`.

Both formats are always available. The same episode link works with `.m4a` and with `.mp3` at the end; `STREAM_FORMAT` only decides which one the feed contains. Extensions are case-sensitive: `.MP3` gives 404.

Episodes that Podimo links directly instead of streaming are left alone: the feed points to Podimo's file.

## How an m4a download works

1. Your app requests `/stream/<token>/<episode ID>.m4a`. The token is Podimo's signed playlist link.
2. podimo-rs checks the link, fetches the playlist and picks the version with the highest bitrate.
3. It fetches all segments, 8 at a time, and pipes the audio through ffmpeg into a regular MP4 file with its index at the front.
4. It stores the file and sends it, with its size. Players can then seek and resume with `Range` requests.

The first download of an episode waits until step 3 is done. If more requests for the same episode arrive in the meantime, they wait for the same file instead of fetching it again. The work also continues when the app gives up, so its next attempt gets the finished file.

A finished file is kept for an hour after its last download, and every link to the same episode uses it. The files take 2 GB at most; when they need more, the least recently used ones are deleted first. They're stored in a folder named `podimo-episodes-…` in the system temp directory: `TMPDIR` on Linux, or `/tmp` when that isn't set, as in the Docker image. After podimo-rs has been killed rather than stopped, its folder can stay behind. You can delete old folders while podimo-rs isn't running.

A `HEAD` request for an episode that isn't ready yet only checks the playlist, and answers without a size.

## How an mp3 download works

1. podimo-rs checks the link and fetches the playlist, as for `m4a`.
2. It fetches the segments in order, up to 4 ahead, and pipes the audio through ffmpeg, which encodes MP3.
3. The MP3 goes to your app while it's being made, without a size, and without `Range` support.

At most 4 MP3 downloads run at the same time. When a download stops partway, because a segment can't be fetched after 3 tries or ffmpeg fails, podimo-rs ends it with an error instead of finishing it normally. Your app sees a failed download, not a shorter file that looks complete. When the app disconnects, podimo-rs stops ffmpeg.

## Limits

- At most 16 episode downloads run at the same time: `m4a` files being prepared, MP3 downloads, and downloads of older `.aac` links. At most 4 of them are MP3.
- A request waits up to 10 seconds for a free slot. Then it gets `503` "Too many downloads at once, please retry", with `Retry-After: 30`.
- Serving an `m4a` file that's already prepared doesn't take a slot, and neither does a `HEAD` request.
- Each segment gets up to 3 tries of 20 seconds, with a pause of 1 and then 2 seconds between tries.

## Errors

| Status | Cause |
| --- | --- |
| 400 | The link is malformed, doesn't point to a Podimo playlist, or has an invalid episode ID. |
| 404 | The link doesn't end in `.m4a` or `.mp3`. |
| 410 "Podcast is gone" | The episode is on the block list. |
| 503 "Too many downloads at once, please retry" | Every slot is taken. Try again after the time in `Retry-After`. |
| 503 "Upstream temporarily unavailable, please retry" | The playlist or its segments can't be fetched, or podimo-rs can't handle the playlist's format. |
| 500 "Something went wrong while fetching the podcasts" | Another failure, for example ffmpeg that can't start. |

The log shows the reason in a line that starts with `stream <episode ID>:`.

## ffmpeg

podimo-rs needs `ffmpeg` on its `PATH` for both formats. The Docker image includes it. At startup the log shows either:

```text
INFO | 2026-09-27T14:09:28Z | episode conversion via ffmpeg version …
```

or, when it's missing:

```text
WARN | 2026-09-27T14:24:18Z | ffmpeg not found (…); HLS episodes can't be served
```

podimo-rs still starts without ffmpeg, but downloads of streamed episodes fail.

## Older links

Feeds from older versions linked to `/stream/<episode ID>.aac?src=<playlist>`. Those links still work. They return the raw AAC audio (`audio/aac`) as it's fetched, without ffmpeg.

## Next

- [[Configuration]] to set `STREAM_FORMAT`.
- [[How It Works]] for the whole request flow.
