# Troubleshooting

Find the symptom, check the log line, and apply the fix.

## Get useful logs

With Docker:

```bash
docker logs podimo
```

Each line looks like `LEVEL | time | message`. Problems show up as `WARN` or `ERROR`.

- `RUST_LOG=warn` shows only warnings and errors.
- `DEBUG=true` prints the configuration at startup. That printout contains your email address and your `HTTP_PROXY` value.
- Before you share a log, remove email addresses, feed URLs and API keys.

## podimo-rs doesn't start

| Log | Cause | Fix |
| --- | --- | --- |
| ``Error: loading configuration … STREAM_FORMAT must be `mp3` or `m4a`, got `…` `` | `STREAM_FORMAT` has another value, or is empty. | Set it to `m4a` or `mp3`, or remove it. |
| `Error: parsing PODIMO_BIND_HOST=localhost:12104 … invalid socket address syntax` | `PODIMO_BIND_HOST` has a host name. | Use an IP address: `127.0.0.1:12104` or `0.0.0.0:12104`. |
| `Error: binding 127.0.0.1:12104 …` | Another program uses the port. | Stop that program, or use another port. |

## It starts, but something is off

| Symptom or log | Cause | Fix |
| --- | --- | --- |
| `WARN … ffmpeg not found (…); HLS episodes can't be served` | ffmpeg isn't on the `PATH`. This only happens outside the Docker image. | Install ffmpeg. |
| `WARN … ENABLE_LIBRARY=true requires LOCAL_CREDENTIALS=true — disabling library.` | The library needs `LOCAL_CREDENTIALS=true`. | Turn it on, with `PODIMO_EMAIL` and `PODIMO_PASSWORD`. See [[Audiobooks and Audiobookshelf]]. |
| `WARN … persist tokens key …` (or `podcasts`, `head`, …) | podimo-rs can't write to `CACHE_DIR`. | Make the cache folder writable. |
| Other devices can't open the web form. | podimo-rs listens on `127.0.0.1`. | Set `PODIMO_BIND_HOST=0.0.0.0:12104`. In Docker, check that nothing sets it to `127.0.0.1:12104`: `.env.example` has that line, so a copy of it used as an env file does. |
| The container shows as unhealthy after you changed the port in `PODIMO_BIND_HOST`. | The image's health check always calls port 12104. | Keep 12104 inside the container, and change the host side: `-p 8080:12104`. |
| A setting in `.env` has no effect. | An environment variable with the same name wins, or a line above it can't be read, which stops the rest of the file. | Remove the variable from the environment, or fix the line. |
| A change to `.block-list` has no effect. | The block list is read at startup. | Restart podimo-rs. |

## The app can't load the feed

Check the status code with curl first; see step 7 of [[Getting Started]].

| Status and text | Cause | Fix |
| --- | --- | --- |
| 401 "You need to login with the correct credentials for Podimo." | The request has no login, the email address isn't valid, or the password is empty. | Create the URL again with the web form. Check that your app accepts a login in the URL. |
| 400 "Invalid region" or "Invalid locale" | The region or locale in the URL isn't one podimo-rs knows. | Use the values from the web form. |
| 400 "Invalid podcast id format" or "Invalid audiobook id format" | The ID contains characters other than 0–9, a–f and `-`. | Take the ID from a Podimo link again. |
| 400 "Invalid limit (must be a positive integer)" | `limit=` isn't a whole number of 1 or more. | Fix or remove `limit=`. |
| 404 "Podcast not found. Are you sure you have the correct ID?" | Podimo doesn't know this ID. This text is also used for audiobooks. | Check the ID. For an audiobook, the URL needs `/audiobook/`, not `/feed/`. |
| 404 "404 Not found." | The URL doesn't end in `.xml`, or the path is wrong. | Create the URL again with the web form. |
| 410 "Podcast is gone" | The ID or the URL's code is on the block list. | Remove it from `.block-list` and restart. |
| 500 "Something went wrong while fetching the podcasts" | Look for the log line that starts with `internal error:`. | See below. |
| 503 "Upstream temporarily unavailable, please retry" | Look for the log line that starts with `upstream auth failure:`. | See below. |

Log lines behind a 500:

- `internal error: LOCAL_CREDENTIALS enabled but PODIMO_EMAIL unset` (or `PODIMO_PASSWORD unset`): set the missing variable.
- `internal error: fetch podcasts: graphql error: …` or `fetch audiobook: …`: Podimo answered with an error. The message after it says why.
- `internal error: rss render: HEAD probe failed for audiobook …`: podimo-rs couldn't check the audiobook's file. Try again later ([#32](https://github.com/midasvo/podimo-rs/issues/32)).

Log lines behind a 503:

- `upstream auth failure: upstream unavailable: …`: podimo-rs couldn't reach Podimo, or Podimo blocked it. See [[Cloudflare and Proxies]].
- `upstream auth failure: graphql error: …`: Podimo rejected the login, for example because of a wrong password. podimo-rs answers 503 here instead of 401 ([#33](https://github.com/midasvo/podimo-rs/issues/33)).

## Episodes

| Symptom or log | Cause | Fix |
| --- | --- | --- |
| An episode is missing from the feed. The log says `feed entry skipped: HEAD probe failed for episode …`. | podimo-rs couldn't check the size of a file that Podimo links directly. | Try again later ([#32](https://github.com/midasvo/podimo-rs/issues/32)). |
| Episode links start with `http://` or an internal address. | The reverse proxy doesn't pass the public address. | See [[Reverse Proxy]]. |
| A download fails right away with 503. The log says `stream <ID>: …`. | podimo-rs couldn't fetch the episode's playlist, or can't handle its format. The rest of the log line says which. | Try again later. If it keeps failing, report the log line in an issue. |
| A download fails with 500. The log says `internal error: stream <ID>: transcode: could not start ffmpeg: …`. | ffmpeg is missing. | Install ffmpeg, or use the Docker image. |
| A download stops partway. The log says `segment fetch failed (attempt …/3)` or `stream <ID> aborted: …`. | A segment couldn't be fetched, or the client read too slowly ([#27](https://github.com/midasvo/podimo-rs/issues/27)). | Try the download again. |
| New episodes take a while to appear. | Episode lists are cached for `PODCAST_CACHE_TIME` (6 hours), and feed responses allow clients to cache them for 15 minutes. | Wait, or lower `PODCAST_CACHE_TIME`. |

## Web form

| Symptom | Cause | Fix |
| --- | --- | --- |
| "ID is not valid" for a podimo.com show page | Show pages on podimo.com don't have the ID in their address. | Use a link or ID that contains the show's ID. See [[Getting Started]]. |
| An audiobook link from podimo.com gives a `/feed/` URL. | podimo.com uses `/audiobooks/`; the form only recognizes `/audiobook/`. | Change `/audiobooks/` to `/audiobook/`, or change `/feed/` to `/audiobook/` in the generated URL. |
| The error reads like "Email is requiredPassword is required". | Each empty field adds its message, without a space. | Fill in every field. |
| The copy button says "Clipboard unavailable". | Browsers only allow copying from HTTPS pages and from localhost. | Select the URL and copy it by hand. |

## Library

| Message or symptom | Cause | Fix |
| --- | --- | --- |
| "Library is not enabled. Set ENABLE_LIBRARY=true (requires LOCAL_CREDENTIALS=true)." | The library is off. | See [[Audiobooks and Audiobookshelf]]. |
| "That looks like a podcast URL. The library only stores audiobooks." | The input has no `/audiobook/` or `/audioboek/`, for example an ID on its own or a podimo.com `/audiobooks/` link ([#34](https://github.com/midasvo/podimo-rs/issues/34)). | Use a link with `/audiobook/`. |
| "That book is already in your library." | The book is already listed. | Nothing to do, or Forget it first. |
| "Library add failed: target directory … already exists and is not managed by podimo-rs …" | The book's `<Author>/<Title>` folder exists: your own book, or one you forgot earlier. | Move, rename or delete that folder. |
| "Login failed: …" or "Couldn't fetch audiobook metadata: …" | The login or the request to Podimo failed. | Check `PODIMO_EMAIL`, `PODIMO_PASSWORD` and the log. |
| "Audiobook not found upstream." | Podimo doesn't know this ID. | Check the link. |
| A book shows Failed: "interrupted by restart". | podimo-rs restarted during the download. | Forget the book, delete its folder, and add it again ([#35](https://github.com/midasvo/podimo-rs/issues/35)). |
| The page shows an old status. | The browser shows a cached copy ([#34](https://github.com/midasvo/podimo-rs/issues/34)). | Reload the page. |
| `/setup` shows "Doesn't exist" or "Read-only (or no permission)" for `LIBRARY_DIR`. | The folder isn't mounted, or podimo-rs can't write to it. | Fix the volume, and check it with **Probe another path**. |

## Known issues

These open issues affect users. The [issue tracker](https://github.com/midasvo/podimo-rs/issues) has the current state.

| Issue | Effect |
| --- | --- |
| [#22](https://github.com/midasvo/podimo-rs/issues/22) | A ScraperAPI or ZenRows key can show up in logs and on `/library`; ZenRows drops podimo-rs's headers. |
| [#23](https://github.com/midasvo/podimo-rs/issues/23) | Anyone who can reach `/setup` can check any path on the server. |
| [#24](https://github.com/midasvo/podimo-rs/issues/24) | Cached feeds are shared between accounts; every `limit` value gets its own cache entry. |
| [#25](https://github.com/midasvo/podimo-rs/issues/25) | The block list is case-sensitive, can be bypassed with encoded characters, and doesn't cover `/stream`. |
| [#26](https://github.com/midasvo/podimo-rs/issues/26) | No limit on simultaneous `.m4a` downloads; MP3 requests can wait forever for a slot. |
| [#27](https://github.com/midasvo/podimo-rs/issues/27) | Slow or paused clients can have downloads cut off. |
| [#29](https://github.com/midasvo/podimo-rs/issues/29) | Episode links break behind proxies that don't send `X-Forwarded-Proto` or that rewrite `Host`. |
| [#30](https://github.com/midasvo/podimo-rs/issues/30) | Episode dates aren't in RFC 822 format, audiobook dates have the wrong weekday, and some characters break strict feed readers. |
| [#32](https://github.com/midasvo/podimo-rs/issues/32) | File-size checks cache error responses and have no fallback. |
| [#33](https://github.com/midasvo/podimo-rs/issues/33) | A wrong password gives 503 instead of 401; a token Podimo rejects keeps being used. |
| [#34](https://github.com/midasvo/podimo-rs/issues/34) | Library: an ID on its own is refused, region and locale are fixed, long titles fail, pages are cached for 15 minutes. |
| [#35](https://github.com/midasvo/podimo-rs/issues/35) | Failed library downloads can't be retried from the page. |

Found something else? [Open an issue](https://github.com/midasvo/podimo-rs/issues/new), and leave out your email address, feed URLs and keys.

## Next

- [[Configuration]] for every setting.
- [[Home]] for an overview.
