# Audiobooks and Audiobookshelf

podimo-rs offers two ways to get Podimo audiobooks outside the Podimo app: an audiobook feed, or a library that downloads books as files.

| | Audiobook feed | Library |
| --- | --- | --- |
| Address | `/audiobook/<ID>.xml` | `/library` |
| What you get | A feed with one episode: the whole book | A folder per book, with the audio, the cover and the details |
| Where the audio comes from | Your app downloads it from Podimo, through a signed link that expires | podimo-rs downloads it once and keeps it |
| Settings | None | `ENABLE_LIBRARY=true` and `LOCAL_CREDENTIALS=true` |

## The audiobook feed

Create it with the web form, as in [[Getting Started]]. Paste a link with `/audiobook/` in it. On podimo.com, audiobook pages use `/audiobooks/`; change that to `/audiobook/` first.

The feed has one item with the book's title, description, narrators, publisher, cover and length. Its publication date is 1 January of the year the book was published.

The item links straight to Podimo's signed audio link, not to podimo-rs. podimo-rs asks Podimo for a new link at most every `AUDIOBOOK_AUDIO_CACHE_TIME`, 10 minutes by default. Signed links expire, so download the book soon after your app refreshes the feed. If a download fails, refresh the feed and try again.

## The library

The library downloads books into a folder, laid out as `<Author>/<Title>/` with the audio, the cover and a `metadata.json` in Audiobookshelf's format.

**You need:**

- A personal instance: the library only works with `LOCAL_CREDENTIALS=true`, so it logs in with the account in `PODIMO_EMAIL` and `PODIMO_PASSWORD`. Anyone who can reach the instance can use it, so keep it private. See [[Security]].
- A folder for the books.

### Set it up

1. Add the library settings and a volume for the books. With Compose:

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
         LOCAL_CREDENTIALS: "true"
         PODIMO_EMAIL: you@example.com
         PODIMO_PASSWORD: your-password
         PODIMO_REGION: nl
         PODIMO_LOCALE: nl-NL
         ENABLE_LIBRARY: "true"
         LIBRARY_DIR: /library
       volumes:
         - ./cache:/app/cache
         - ./audiobooks:/library
   ```

   This file now contains your Podimo password, so keep it private. Set `PODIMO_REGION` and `PODIMO_LOCALE` to your account's region and language; [[Configuration]] lists the values.

2. Start it and check the log. If it says `ENABLE_LIBRARY=true requires LOCAL_CREDENTIALS=true — disabling library.`, `LOCAL_CREDENTIALS` isn't on.

3. Open `/setup`, for example <http://localhost:12104/setup>. Under **Library status** you should see:
   - `ENABLE_LIBRARY` with **Active**;
   - `LOCAL_CREDENTIALS` with **OK**;
   - `LIBRARY_DIR` with **OK**, and yes for Exists, Is dir, Writable and Readable.

   With **Probe another path** you can test any folder the way podimo-rs sees it, before you change a volume. The probe writes and deletes a small test file.

4. Open `/library`, paste an audiobook link or ID, and click **Add to library**. podimo-rs logs in, fetches the book's details, and downloads the cover and the audio in the background.

5. Reload the page to follow the download; it doesn't update by itself. A book goes from Queued to Downloading with a percentage, and ends as Ready, with a **Download .mp3** button, or as Failed, with the reason and a **Retry** button.

### Which input the library accepts

- An audiobook ID on its own.
- A link with `/audiobook/` or `/audioboek/` and an ID, like `https://open.podimo.com/audiobook/<ID>`.
- Not podimo.com's `/audiobooks/` links: they get "That looks like a podcast URL. The library only stores audiobooks." Change `/audiobooks/` to `/audiobook/`, or paste only the ID.

The library logs in with `PODIMO_REGION` and `PODIMO_LOCALE`, `nl` and `nl-NL` by default.

## What's on disk

```text
LIBRARY_DIR/
  <Author>/
    <Title>/
      <Title>.mp3
      cover.jpg
      metadata.json
      podimo-state.json
```

- `<Author>` holds all authors, separated by commas. Characters that file names can't hold (`/ \ : * ? " < > |`) become spaces, and each name is cut to 200 bytes.
- While a download runs, the audio is `<Title>.mp3.partial`. podimo-rs renames it when the download is complete.
- `metadata.json` has the title, authors, narrators, description, year and publisher.
- `podimo-state.json` is podimo-rs's own record of the book: its ID, status, progress and any error.

The Docker image runs podimo-rs as root, so the folders and files it creates belong to root.

## Sharing the folder with Audiobookshelf

Mount the same folder into Audiobookshelf and add it to a book library there. podimo-rs is careful with a folder that also holds your own books:

- It doesn't add a book when its `<Author>/<Title>` folder already exists. The error names the folder.
- **Forget** deletes only `podimo-state.json` and an unfinished `<Title>.mp3.partial`. The audio, the cover and `metadata.json` stay, so Audiobookshelf keeps seeing the book.
- It never deletes files it didn't create.

Because the folder stays after **Forget**, adding the same book again is refused until you move or delete its `<Author>/<Title>` folder yourself.

## Failed downloads

A download that fails shows the reason and a **Retry** button. Books that were Queued or Downloading when podimo-rs stopped come back as Failed, with the reason "interrupted by restart".

**Retry** fetches the book's details again, logging in first if there's no saved login, and restarts the download in the same folder.

## Links with `&amp;`

Some clients leave `&amp;` in a feed URL instead of turning it into `&`. The parameters then arrive as `amp;region`, `amp;locale` and `amp;limit`. podimo-rs reads those too, so such feeds keep working.

## Known gaps

- **No chapters.** Podimo delivers an audiobook as one audio file without chapter marks.
- **podimo.com's `/audiobooks/` links** aren't recognized, by the web form or by the library.

## Next

- [[Configuration]] for all library settings.
- [[Troubleshooting]] if a book fails.
