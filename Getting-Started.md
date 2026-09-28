# Getting Started

This page takes you from a running podimo-rs to a Podimo show or audiobook in your podcast app.

**You need:**

- podimo-rs running. See [[Installation]].
- The email address and password of your Podimo account.
- The ID of the show or audiobook, or a link that contains it. Step 3 explains which links work.

## 1. Make sure you have a Podimo password

podimo-rs logs in with an email address and a password. If you log in to Podimo with Apple, Facebook or Google, the web form suggests these steps:

1. Log in to Podimo the way you normally do.
2. Find the email address of your account on the settings page. With Apple, it can be a relay address that ends in `@privaterelay.appleid.com`.
3. Log out.
4. Use "Forgot password" with that email address, and set a password with the link Podimo sends you.
5. Check that you can log in to Podimo with that email address and the new password.

## 2. Open the web form

Open podimo-rs in a browser, for example <http://localhost:12104>. The form asks for:

- **Podimo email** and **Podimo password**. These fields are hidden when the instance runs with `LOCAL_CREDENTIALS=true`.
- **Podcast or audiobook URL / ID**.
- **Region** and **Locale**.

The form doesn't contact Podimo. It only builds your feed URL, so a wrong password shows up later, when your app loads the feed.

## 3. Paste the show or audiobook

podimo-rs needs the ID of the show or audiobook: a code like `de9b2081-9fc5-489f-b9d3-d744ed9cab20`. Paste the ID on its own, or a link that contains it.

| You paste | The form makes |
| --- | --- |
| A link with `/audiobook/` or `/audioboek/` and an ID, like `https://open.podimo.com/audiobook/<ID>` | An audiobook feed |
| Any other link with an ID in it, like `https://open.podimo.com/podcast/<ID>` | A show feed |
| An ID on its own | A show feed |

Watch out with addresses from podimo.com:

- **Audiobook pages** look like `https://podimo.com/nl/audiobooks/<ID>`. Because of the plural `audiobooks`, the form makes a show feed from them. Change `audiobooks` to `audiobook` before you paste the link.
- **Show pages** look like `https://podimo.com/nl/shows/<name>`. They don't contain the show's ID, so the form answers "ID is not valid".
- **Episode pages** end in `/episode/<ID>`. That's the ID of the episode, not of the show, but the form uses it anyway.

## 4. Pick a region and locale

podimo-rs sends the region and locale to Podimo when it logs in with your account. The locale is also the feed's language when Podimo doesn't provide one. Pick the ones that fit your Podimo account. The form starts with Nederland and `nl-NL`.

- Regions: `nl` Nederland, `de` Deutschland, `dk` Danmark, `es` España, `latam` America latina, `en` International, `mx` Mexico, `no` Norge, `fi` Suomi, `uk` United Kingdom.
- Locales: `nl-NL`, `de-DE`, `da-DK`, `es-ES`, `en-US`, `es-MX`, `no-NO`, `fi-FI`, `en-GB`.

## 5. Create and copy the feed URL

Click **Create RSS URL**. The next page shows your feed URL and a **Copy to clipboard** button. If the button says "Clipboard unavailable", select the URL and copy it by hand. Browsers only allow copying from HTTPS pages and from localhost.

A feed URL looks like this:

```text
http://you%40example.com%2Cnl%2Cnl-NL:your-password@localhost:12104/feed/de9b2081-9fc5-489f-b9d3-d744ed9cab20.xml?7a2db80970&region=nl&locale=nl-NL
```

| Part | Meaning |
| --- | --- |
| `you%40example.com%2Cnl%2Cnl-NL` | Your email, region and locale, separated by encoded commas (`%2C`). |
| `your-password` | Your Podimo password. Characters like `@`, `:` and `,` are encoded, for example as `%40`. |
| `http://` and `localhost:12104` | The address from `PODIMO_PROTOCOL` and `PODIMO_HOSTNAME`. |
| `/feed/…xml` | A show. Audiobooks use `/audiobook/…xml`. |
| `7a2db80970` | A random code that is different for every URL the form makes. You can block a single URL with it; see the block list on [[Configuration]]. |
| `region=nl&locale=nl-NL` | Only used when the instance runs with `LOCAL_CREDENTIALS=true`. |

If your app runs on another device, the address part has to be one that device can reach. Set `PODIMO_HOSTNAME` (and `PODIMO_PROTOCOL`) and restart, or edit that part of the URL by hand. See [[Reverse Proxy]].

With `LOCAL_CREDENTIALS=true`, the URL has no email or password in it.

## 6. Limit the number of episodes (optional)

To keep only the newest episodes, add `&limit=` and a number to the end of the URL:

```text
…&region=nl&locale=nl-NL&limit=20
```

podimo-rs then asks Podimo for only as many episodes as it needs, which is faster for shows with many episodes. The number has to be a whole number of at least 1. Audiobook feeds ignore it.

## 7. Test the URL

You can test the URL with curl before you add it to your app. Put it in single quotes:

```bash
curl -sS -o /dev/null -w '%{http_code}\n' 'YOUR_FEED_URL'
```

In Windows PowerShell, `curl` is a different command. Use this instead:

```powershell
curl.exe -sS -o NUL -w '%{http_code}\n' 'YOUR_FEED_URL'
```

`200` means the feed works. For any other number, see [[Troubleshooting]].

## 8. Add the feed to your app

In your podcast app, look for an option to add a podcast by URL. Some apps call it a private or custom feed. Paste the whole feed URL. The app has to accept a URL with a username and password in it.

## Keep the feed URL private

The URL contains your Podimo password. Anyone who has it can log in to your Podimo account. Don't post or share it, and leave it out of bug reports. If your app syncs subscriptions to an online account, the URL is stored there as well.

If a feed URL leaks, change your Podimo password and clear podimo-rs's saved logins. [[Security]] explains how.

## Next

- Something failed? See [[Troubleshooting]].
- To change the defaults, see [[Configuration]].
- To keep audiobooks as files, for example for Audiobookshelf, see [[Audiobooks and Audiobookshelf]].
