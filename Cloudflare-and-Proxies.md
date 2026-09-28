# Cloudflare and Proxies

This page helps when Podimo blocks the server that runs podimo-rs. It explains the three proxy settings and what each one can see.

## Why it happens

Podimo's API runs behind Cloudflare, which often blocks requests from data centers: VPS and cloud hosting. From a home internet connection, podimo-rs usually works without a proxy.

## How to recognize it

Feed requests fail with `503` and the text "Upstream temporarily unavailable, please retry". The log shows the reason:

```text
ERROR | … | upstream auth failure: upstream unavailable: Podimo returned status <status> (target host: podimo.com)
```

Two related endings of that line:

- `upstream unavailable: error sending request for url (…)`: podimo-rs couldn't connect at all.
- `upstream unavailable: invalid JSON: …`: the answer wasn't the data podimo-rs expects.

If the line says `upstream auth failure: graphql error: …` instead, Podimo did answer, but rejected the login. Check your email address and password ([#33](https://github.com/midasvo/podimo-rs/issues/33)).

## The options

Set at most one of these.

| Setting | What goes through it | What the service can see |
| --- | --- | --- |
| `HTTP_PROXY` | Every HTTPS request podimo-rs makes: Podimo API calls, the episode audio podimo-rs streams, file-size checks and library downloads | Only which hosts podimo-rs connects to. HTTPS is tunneled through the proxy. |
| `SCRAPER_API` | Podimo API calls: logins, episode lists and audiobook details | Everything in those calls, including your email address, password and login token |
| `ZENROWS_API` | The same as `SCRAPER_API` | The same as `SCRAPER_API` |

podimo-rs picks the route for API calls in this order:

1. `SCRAPER_API` when it's set.
2. Otherwise `ZENROWS_API` when it's set.
3. Otherwise Podimo directly.

`HTTP_PROXY` works one level below that: when it's set, every request goes through it, including requests to ScraperAPI or ZenRows.

## HTTP_PROXY

```yaml
    environment:
      HTTP_PROXY: http://proxy.example.com:8080
```

- Use an `http://` address. Without a scheme, podimo-rs assumes `http://`.
- `socks5://` addresses don't work. podimo-rs starts without a warning, but no request goes through the proxy.
- Streamed episode audio goes through the proxy too. With a proxy that charges per gigabyte, every episode download costs traffic.
- With `DEBUG=true`, the full `HTTP_PROXY` value is printed at startup, including a password in it.

When `HTTP_PROXY` isn't set, podimo-rs's HTTP client also uses the standard `HTTPS_PROXY` (or `https_proxy`) and `ALL_PROXY` variables, and skips the hosts listed in `NO_PROXY`. When `HTTP_PROXY` is set, it wins, and those are ignored.

## SCRAPER_API

podimo-rs sends its API calls to `https://api.scraperapi.com?api_key=<key>&url=<Podimo API>&keep_headers=true`. Only the API calls go through ScraperAPI: episode audio still comes straight from Podimo.

## ZENROWS_API

podimo-rs sends its API calls to `https://api.zenrows.com/v1/?apikey=<key>&url=<Podimo API>`. [#22](https://github.com/midasvo/podimo-rs/issues/22) reports that ZenRows then drops the headers podimo-rs sends, which breaks logins. Until that's fixed, use `HTTP_PROXY` or `SCRAPER_API`.

## Keep your API key out of logs

For both services, the API key is part of the request address. When a request fails, the error message can contain that address, key included. It ends up in the log, and for the library also on the `/library` page ([#22](https://github.com/midasvo/podimo-rs/issues/22)). If other people could see either, create a new key.

## Check that it works

1. Restart podimo-rs after you change a setting.
2. With `DEBUG=true`, the startup lines show `HTTP_PROXY: Some("…")`, `ZENROWS_API set: true` or `SCRAPER_API set: true`.
3. Request a feed. It should return `200`, and the `upstream auth failure` line should be gone from the log.

## Next

- [[Security]] for what else to keep private.
- [[Troubleshooting]] for other errors.
