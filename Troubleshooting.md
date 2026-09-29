Find the symptom, check the log line, and apply the fix.

## Get useful logs

With Docker:

```bash
docker logs podimo
```

Each line looks like `LEVEL | time | message`. Problems show up as `WARN` or `ERROR`.

- `RUST_LOG=warn` shows only warnings and errors.
- `DEBUG=true` prints the configuration at startup, including your email address.
- Before you share a log, remove email addresses and feed URLs.

## podimo-rs doesn't start

| Log | Cause | Fix |
| --- | --- | --- |
| ``Error: loading configuration … STREAM_FORMAT must be `mp3` or `m4a`, got `…` `` | `STREAM_FORMAT` has another value, or is empty. | Set it to `m4a` or `mp3`, or remove it. |
| ``Error: loading configuration … PODIMO_REGION must be one of nl, de, … got `…` `` | `PODIMO_REGION` isn't one of the listed values. | Use a value from the list, in lower case. |
| ``Error: loading configuration … PODIMO_LOCALE must be one of nl-NL, de-DE, … got `…` `` | `PODIMO_LOCALE` isn't one of the listed values. | Use a value from the list, like `de-DE`. |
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
| Old `podimo-episodes-…` folders pile up in the temp directory. | podimo-rs was killed rather than stopped, and couldn't clean up its folder. | Delete the old folders while podimo-rs isn't running. |

## The app can't load the feed

Check the status code with curl first; see step 7 of [[Getting Started]].

| Status and text | Cause | Fix |
| --- | --- | --- |
| 401 "You need to login with the correct credentials for Podimo." | The request has no login, the email address isn't valid, or Podimo rejected the email address or password. A rejected login isn't logged. | Check that you can log in to Podimo with the same email address and password. Create the URL again with the web form. Check that your app accepts a login in the URL. |
| 400 "Invalid region" or "Invalid locale" | The region or locale in the URL isn't one podimo-rs knows. | Use the values from the web form. |
| 400 "Invalid podcast id format" or "Invalid audiobook id format" | The ID contains characters other than 0–9, a–f and `-`. | Take the ID from a Podimo link again. |
| 400 "Invalid limit (must be a positive integer)" | `limit=` isn't a whole number of 1 or more. | Fix or remove `limit=`. |
| 404 "Podcast not found. Are you sure you have the correct ID?" | Podimo doesn't know this ID. This text is also used for audiobooks. | Check the ID. For an audiobook, the URL needs `/audiobook/`, not `/feed/`. |
| 404 "404 Not found." | The URL doesn't end in `.xml`, or the path is wrong. | Create the URL again with the web form. |
| 410 "Podcast is gone" | The ID or the URL's code is on the block list. | Remove it from `.block-list` and restart. |
| 500 "Something went wrong while fetching the podcasts" | Look for the log line that starts with `internal error:`. | See below. |
| 503 "Upstream temporarily unavailable, please retry" | podimo-rs couldn't reach Podimo, or Podimo blocked it. The log line starts with `upstream auth failure: upstream unavailable:`. | See [[Cloudflare and Proxies]]. |

Log lines behind a 500:

- `internal error: LOCAL_CREDENTIALS enabled but PODIMO_EMAIL unset` (or `PODIMO_PASSWORD unset`): set the missing variable.
- `internal error: fetch podcasts: graphql error: …` or `fetch audiobook: …`: Podimo answered with an error. The message after it says why. If a saved login was used, podimo-rs deletes it, so the next request logs in again.
- `internal error: rss render: HEAD probe failed for audiobook …`: podimo-rs couldn't reach the audiobook's file to check its size, and had no size saved. Try again later.

## Episodes

| Symptom or log | Cause | Fix |
| --- | --- | --- |
| An episode is missing from the feed. The log says `feed entry skipped: HEAD probe failed for episode …`. | podimo-rs couldn't reach the file of an episode that Podimo links directly, and had no size saved. | Try again later. |
| `WARN … HEAD probe failed for …, using its expired cached size: …` | The size check failed, so podimo-rs used the size it had saved before. | Nothing; the episode stays in the feed. |
| `INFO … HEAD probe for … answered <status>; length unknown` | The file's server answered the size check with an error. The feed lists the episode with length 0. | Nothing. |
| Episode links start with `http://` or an internal address. | The reverse proxy doesn't pass the public address. | See [[Reverse Proxy]]. |
| An `.m4a` download takes a while to start. | podimo-rs fetches the whole episode before it sends the first byte. | Wait. Later downloads of the same episode within an hour start right away. |
| 503 "Too many downloads at once, please retry" | 16 downloads are already running, or 4 MP3 downloads. | Try again after 30 seconds. |
| A download fails with 503 "Upstream temporarily unavailable, please retry". The log says `stream <ID>: …`. | podimo-rs couldn't fetch the episode's playlist or segments, or can't handle its format. The rest of the log line says which. | Try again later. If it keeps failing, report the log line in an issue. |
| A download fails with 500. The log says `internal error: stream <ID>: …`. | ffmpeg couldn't start (`could not start ffmpeg`), or another step failed. | Install ffmpeg, or use the Docker image. Otherwise, report the log line. |
| An MP3 download stops partway. The log says `stream <ID> aborted: …`. | A segment couldn't be fetched, or ffmpeg failed. | Try again. |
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
| "That looks like a podcast URL. The library only stores audiobooks." | The input is a link without `/audiobook/` or `/audioboek/`, for example podimo.com's `/audiobooks/` links. | Use a link with `/audiobook/`, or paste only the ID. |
| "That book is already in your library." | The book is already listed. | Nothing to do. |
| "Library add failed: target directory … already exists and is not managed by podimo-rs …" | The book's `<Author>/<Title>` folder exists: your own book, or one you forgot earlier. | Move, rename or delete that folder. |
| "Login failed: …" or "Couldn't fetch audiobook metadata: …" | The login or the request to Podimo failed. | Check `PODIMO_EMAIL`, `PODIMO_PASSWORD`, `PODIMO_REGION` and the log. |
| "Audiobook not found upstream." | Podimo returned no audiobook for this ID. | Check the ID, and that `PODIMO_REGION` matches your account. |
| A book shows Failed, with a reason. | The download failed, or podimo-rs restarted during it ("interrupted by restart"). | Click **Retry**. |
| `/setup` shows "Doesn't exist" or "Read-only (or no permission)" for `LIBRARY_DIR`. | The folder isn't mounted, or podimo-rs can't write to it. | Fix the volume, and check it with **Probe another path**. |
| `/setup/test-path` answers "Path probing is only available with LOCAL_CREDENTIALS=true." | Path checks are off on instances without `LOCAL_CREDENTIALS=true`. | Only needed for the library, which needs `LOCAL_CREDENTIALS=true` anyway. |

## Dev container

[[Contributing]] explains how to open the dev container.

| Symptom or message | Cause | Fix |
| --- | --- | --- |
| The container doesn't start, and the error names `127.0.0.1:12104`. | The container publishes port 12104 on your machine, and something else has it: the dev container of another checkout, or podimo-rs outside the dev container, with `cargo run` or in Docker. | Stop the other one. `docker ps` shows which container has the port. |
| Cargo or rust-analyzer fails with `Permission denied` for a path in `target/`. | `target/` is a Docker volume, and a new volume belongs to root until the container's `postCreateCommand` hands it to your user, `vscode`. That hasn't happened yet, or it failed. | Wait for `postCreateCommand` to finish, then try again. If it failed, run the command yourself: `sudo chown $(id -u):$(id -g) target`. |
| Builds are slow, and the checkout is on a Windows drive. | Cargo is slow on a folder shared from Windows, so the container builds into a Docker volume instead: one per checkout, apart from the `target/` folder on Windows. A new volume is empty, so the first build compiles everything. | Let the first build finish. Later builds only compile what changed. |
| A change to `.devcontainer/` has no effect. | The container still runs from the old files. | Rebuild the container: *Dev Containers: Rebuild Container* in VS Code, *Codespaces: Rebuild Container* in Codespaces. Zed doesn't rebuild it by itself: stop the container (`docker kill <container>`), then open the folder in the container again. |

## Known limitations

- The web form and the library don't recognize podimo.com's `/audiobooks/` links, podimo.com's show pages don't contain a show's ID, and episode pages give the episode's ID. See [[Getting Started]].
- Several error messages on the web form run together.
- Audiobooks have no chapters.
- All users of an instance share one cookie store for requests to Podimo.

Found something else? [Open an issue](https://github.com/midasvo/podimo-rs/issues/new), and leave out your email address, feed URLs and keys.

## Next

- [[Configuration]] for every setting.
- [[Home]] for an overview.
