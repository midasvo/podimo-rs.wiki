# Reverse Proxy

This page puts podimo-rs behind a reverse proxy with HTTPS and its own host name, so your apps can reach it from anywhere.

**You need:**

- podimo-rs running. See [[Installation]].
- A reverse proxy that handles HTTPS, such as Caddy or nginx.
- A host name for podimo-rs. This page uses `podimo.example.com`.

podimo-rs only speaks plain HTTP. HTTPS is the proxy's job.

## Set the public address

The web form builds feed URLs from `PODIMO_PROTOCOL` and `PODIMO_HOSTNAME`. Set them to your public address:

```yaml
    environment:
      PODIMO_BIND_HOST: 0.0.0.0:12104
      PODIMO_HOSTNAME: podimo.example.com
      PODIMO_PROTOCOL: https
      CACHE_DIR: /app/cache
```

## How episode links get their address

Episode links inside a feed point to podimo-rs's `/stream/` route. By default, podimo-rs builds them from the request that fetched the feed, so every client gets links on the address it used itself:

- The host comes from `X-Forwarded-Host`, or else from `Host`. When a header has several values, only the first one counts.
- The scheme is `https` when `X-Forwarded-Proto` is `https`, and `http` when it has another value.
- Without `X-Forwarded-Proto`, a request for `PODIMO_HOSTNAME` gets `PODIMO_PROTOCOL`. Any other host gets `http`.
- Without a usable host header, links use `PODIMO_PROTOCOL://PODIMO_HOSTNAME`.
- The standard `Forwarded` header is ignored.

With `PODIMO_HOSTNAME=podimo.example.com` and `PODIMO_PROTOCOL=https`:

| The feed request arrives with | Episode links start with |
| --- | --- |
| `X-Forwarded-Proto: https` and `X-Forwarded-Host: podimo.example.com` | `https://podimo.example.com` |
| `Host: podimo.example.com`, no `X-Forwarded-Proto` | `https://podimo.example.com` |
| `Host: podimo.example.com` and `X-Forwarded-Proto: http` | `http://podimo.example.com` |
| `Host: 127.0.0.1:12104`, because the proxy replaced it | `http://127.0.0.1:12104` |
| `Host: podimo:12104`, from a container on the same Docker network | `http://podimo:12104` |
| No `Host` header | `https://podimo.example.com` |

## What the proxy has to do

- Pass the public host name on, in `Host` or in `X-Forwarded-Host`.
- Send `X-Forwarded-Proto: https`. Without it, links are still `https` as long as the host is `PODIMO_HOSTNAME`.
- Serve podimo-rs at the root of the host name. Episode links always start with `/stream/`, so an address like `https://example.com/podimo/` doesn't work.

If your proxy replaces `Host` with the internal address and can't be changed, set `STREAM_LINKS_FROM_REQUEST=false`. Episode links then always use `PODIMO_PROTOCOL://PODIMO_HOSTNAME`, for every client.

## Examples

These examples show the parts that matter for podimo-rs. Add your own TLS settings.

Caddy passes the host and sets `X-Forwarded-Proto` by itself:

```caddyfile
podimo.example.com {
	reverse_proxy 127.0.0.1:12104
}
```

nginx needs both headers set:

```nginx
server {
    listen 443 ssl;
    server_name podimo.example.com;
    # ssl_certificate and ssl_certificate_key go here

    location / {
        proxy_pass http://127.0.0.1:12104;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

## Check the episode links

Fetch a feed through the proxy and look at the first episode link. curl asks for your Podimo password:

```bash
curl -sS -u 'you@example.com,nl,nl-NL' 'https://podimo.example.com/feed/SHOW_ID.xml?limit=5' | grep -o '<enclosure url="[^"]*/stream/' | head -1
```

It should print `<enclosure url="https://podimo.example.com/stream/`. If it shows `http://` or an internal address, check the headers above. With `LOCAL_CREDENTIALS=true`, leave out `-u` and its value.

## One instance for the internet and your own network

Because episode links follow the address of the request, one instance can serve both your phone through the proxy and a container on your own Docker network, such as Audiobookshelf. This needs `STREAM_LINKS_FROM_REQUEST` left on.

```mermaid
flowchart LR
    phone["Podcast app on your phone"] -- "https://podimo.example.com" --> proxy["Reverse proxy"]
    proxy -- "Host: podimo.example.com, X-Forwarded-Proto: https" --> podimo["podimo-rs on port 12104"]
    abs["Audiobookshelf on the same Docker network"] -- "http://podimo:12104" --> podimo
```

- Your phone gets episode links that start with `https://podimo.example.com/stream/`.
- Audiobookshelf gets episode links that start with `http://podimo:12104/stream/`.

For Audiobookshelf, create the feed URL with the web form, then change `https` to `http` and `podimo.example.com` to `podimo:12104` (the container name and port).

## Next

- [[Security]] has a checklist for shared instances.
- [[Troubleshooting]] if episodes don't download.
