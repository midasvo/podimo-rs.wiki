# Security

podimo-rs logs in to Podimo with your account and keeps some of that login around. This page explains where your login goes and how to run an instance safely.

## Two ways to log in

| | Default | `LOCAL_CREDENTIALS=true` |
| --- | --- | --- |
| Where the login comes from | Each feed URL carries an email address and password | `PODIMO_EMAIL` and `PODIMO_PASSWORD` on the server |
| Who can use the instance | Anyone with a Podimo login who builds a feed URL | Anyone who can reach it, with your account |
| Feed URLs contain | The email address and password | No login |
| Audiobook library | Off | Can be turned on |
| Meant for | An instance for a few people, each with their own subscription | A personal instance that only you can reach |

With `LOCAL_CREDENTIALS=true`, podimo-rs doesn't ask anyone for a login. Keep such an instance on your own network or behind a VPN.

## Treat feed URLs as secrets

- In the default mode, a feed URL contains your Podimo email address and password. Anyone who has it can log in to your Podimo account.
- With `LOCAL_CREDENTIALS=true`, a feed URL has no password in it, but it works for anyone who can reach the instance.
- Use HTTPS whenever a feed URL travels over a network you don't fully trust. Over plain HTTP, anyone who can see the traffic can read the login. See [[Reverse Proxy]].
- If a feed URL leaks, change your Podimo password, then clear the saved logins as described below.

## Saved logins

After a login, podimo-rs keeps Podimo's login token and reuses it. The token gives full access to the account.

- Tokens are saved under a SHA-256 hash of the email address and password, in `CACHE_DIR/tokens/<hash>.json`, so they survive a restart.
- With `STORE_TOKENS_ON_DISK=false`, tokens stay in memory only, and every account logs in again after a restart.
- A token is reused for `TOKEN_CACHE_TIME`, 5 days by default. When Podimo rejects a saved token earlier, podimo-rs deletes it and logs in again on the next request.
- Expired token files stay on disk until they're overwritten.
- podimo-rs doesn't write passwords to its cache or its log.

To make podimo-rs forget every saved login, stop it, delete the `tokens` folder in `CACHE_DIR`, and start it again.

## Why episode links have no login

Episode links (`/stream/…`) carry Podimo's signed link to the audio in their path. That signature is the credential, so podimo-rs doesn't ask for a login there.

- podimo-rs only fetches playlists, segments and redirects over `https` from hosts that end in `.podimo.com`.
- Anyone who has an episode link can play that episode, as long as Podimo's signature is valid.
- A prepared `.m4a` file is kept for up to an hour after its last download. During that time, every link to the same episode gets the kept file, whatever signature the link carries.
- At most 16 episode downloads run at the same time, 4 of them as MP3. Further requests wait up to 10 seconds for a free slot, then get `503` with `Retry-After`.

## Pages anyone can open

These pages don't ask for a login:

| Path | What anyone who can reach it can do |
| --- | --- |
| `/` | Build feed URLs. The form doesn't contact Podimo. |
| `/healthz` | See that podimo-rs runs. |
| `/setup` | See whether the library is on. With `LOCAL_CREDENTIALS=true`, also check whether any path on the server exists and is writable; the check writes and deletes a small test file there. |
| `/library` | When the library is on: add, retry, forget and download audiobooks, with the owner's Podimo account. |
| `/stream/…` | Play an episode, given a link from a feed. |

The Docker image runs podimo-rs as root, so that test file and all downloads are written as root.

## What users of one instance share

- **Logins, episode lists, audiobook details and signed audiobook links** are kept per account.
- **File sizes** of directly linked episodes and audiobooks are shared.
- **Prepared `.m4a` episode files** are shared: when two users download the same episode within an hour, podimo-rs fetches it once.
- **Cookies:** all requests to Podimo share one cookie store.

## Logs

- `DEBUG=true` prints `PODIMO_EMAIL` at startup. For `HTTP_PROXY`, `SCRAPER_API` and `ZENROWS_API` it only prints whether they're set.
- Error messages about ScraperAPI or ZenRows name only the service's host, not the API key.
- Remove your email address and feed URLs before you share a log.

## What a proxy can see

- With `SCRAPER_API` or `ZENROWS_API`, every call to Podimo's API goes through that service. That includes the login with your email address and password, and your login token.
- With `HTTP_PROXY`, HTTPS traffic is tunneled through the proxy. The proxy sees which hosts podimo-rs connects to, but not what it sends.

## Checklist for a shared instance

- Serve it over HTTPS only, through a reverse proxy. Don't expose port 12104 to the internet.
- Keep `LOCAL_CREDENTIALS=false` and the library off.
- Set `STORE_TOKENS_ON_DISK=false`, or make sure only you can read `CACHE_DIR`.
- Leave `DEBUG` off.
- If you need a proxy, prefer `HTTP_PROXY` over a scraper service.
- Every user needs their own Podimo subscription.
- Update the image regularly.

## Next

- [[Reverse Proxy]] to add HTTPS.
- [[Cloudflare and Proxies]] for the proxy settings.
