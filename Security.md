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
- A token is reused for `TOKEN_CACHE_TIME`, 5 days by default. Expired files stay on disk until they're overwritten.
- podimo-rs doesn't write passwords to its cache or its log.

To make podimo-rs forget every saved login, stop it, delete the `tokens` folder in `CACHE_DIR`, and start it again.

## Why episode links have no login

Episode links (`/stream/…`) carry Podimo's signed link to the audio in their path. That signature is the credential, so podimo-rs doesn't ask for a login there.

- podimo-rs only follows the link if it points to an `https` playlist (`.m3u8`) on a host that ends in `.podimo.com`.
- Anyone who has an episode link can play that episode, as long as Podimo's signature is valid.
- Every MP3 download is re-encoded, and the number of `.m4a` downloads at the same time isn't limited ([#26](https://github.com/midasvo/podimo-rs/issues/26)).

## Pages anyone can open

These pages don't ask for a login:

| Path | What anyone who can reach it can do |
| --- | --- |
| `/` | Build feed URLs. The form doesn't contact Podimo. |
| `/healthz` | See that podimo-rs runs. |
| `/setup` | See the library settings, also when the library is off. Its path check (`/setup/test-path`) tells whether any path on the server exists and is writable, by writing and deleting a small test file there ([#23](https://github.com/midasvo/podimo-rs/issues/23)). |
| `/library` | When the library is on: add, forget and download audiobooks, with the owner's Podimo account. |
| `/stream/…` | Play an episode, given a link from a feed. |

The Docker image runs podimo-rs as root, so that test file is written as root.

## What users of one instance share

- **Logins:** each account has its own token.
- **Episode lists, audiobook details and signed audiobook links:** these are cached per show or audiobook, not per account. Everyone who requests the same show within `PODCAST_CACHE_TIME` gets the feed that the first request produced, including its signed links ([#24](https://github.com/midasvo/podimo-rs/issues/24)).
- **Cookies:** all requests to Podimo share one cookie store.

## Logs

- `DEBUG=true` prints `PODIMO_EMAIL` and the full `HTTP_PROXY` value at startup. A proxy URL with `user:password@` in it ends up in the log.
- When a request through ScraperAPI or ZenRows fails, the error message can contain the API key. It lands in the log, and for the library also on the `/library` page ([#22](https://github.com/midasvo/podimo-rs/issues/22)). If others could see either, create a new key.
- Remove your email address, feed URLs and keys before you share a log.

## What a proxy can see

- With `SCRAPER_API` or `ZENROWS_API`, every call to Podimo's API goes through that service. That includes the login with your email address and password, and your login token.
- With `HTTP_PROXY`, HTTPS traffic is tunneled through the proxy. The proxy sees which hosts podimo-rs connects to, but not what it sends.

## Checklist for a shared instance

- Serve it over HTTPS only, through a reverse proxy. Don't expose port 12104 to the internet.
- Keep `LOCAL_CREDENTIALS=false` and the library off.
- Set `STORE_TOKENS_ON_DISK=false`, or make sure only you can read `CACHE_DIR`.
- Block `/setup` at the reverse proxy. [[Reverse Proxy]] shows how.
- Leave `DEBUG` off.
- If you need a proxy, prefer `HTTP_PROXY` over a scraper service.
- Keep in mind that cached feeds are shared between accounts, and that every user needs their own Podimo subscription.
- Update the image regularly.

## Next

- [[Reverse Proxy]] to add HTTPS.
- [[Cloudflare and Proxies]] for the proxy settings.
