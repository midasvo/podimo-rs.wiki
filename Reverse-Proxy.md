# Reverse Proxy

This page puts podimo-rs behind a reverse proxy with HTTPS and its own host name, so your apps can reach it from anywhere.

**You need:**

- podimo-rs running. See [[Installation]].
- A reverse proxy that handles HTTPS, such as Caddy or nginx.
- A host name for podimo-rs. This page uses `podimo.example.com`.

podimo-rs only speaks plain HTTP. HTTPS is the proxy's job.

## Two kinds of links

podimo-rs builds two kinds of links, each in its own way.

**Feed URLs** come from the web form. They use `PODIMO_PROTOCOL` and `PODIMO_HOSTNAME`, so set those to your public address:

```yaml
    environment:
      PODIMO_BIND_HOST: 0.0.0.0:12104
      PODIMO_HOSTNAME: podimo.example.com
      PODIMO_PROTOCOL: https
      CACHE_DIR: /app/cache
```

**Episode links** inside a feed point to podimo-rs's `/stream/` route. podimo-rs builds them from the request that fetched the feed, so every client gets links on the address it used itself. Your proxy has to pass that address on.

## What the proxy has to send

For episode links, podimo-rs uses:

- the host from `X-Forwarded-Host`, or else from `Host`;
- `https` when `X-Forwarded-Proto` is `https`, and `http` in every other case;
- `PODIMO_PROTOCOL://PODIMO_HOSTNAME` only when there is no usable host header at all.

When a header has several values, only the first one counts. The standard `Forwarded` header is ignored.

| The feed request arrives with | Episode links start with |
| --- | --- |
| `X-Forwarded-Proto: https` and `X-Forwarded-Host: podimo.example.com` | `https://podimo.example.com` |
| `Host: podimo.example.com`, but no `X-Forwarded-Proto` | `http://podimo.example.com` |
| `Host: 127.0.0.1:12104`, because the proxy replaced it | `http://127.0.0.1:12104` |
| `Host: podimo:12104`, from a container on the same Docker network | `http://podimo:12104` |
| No `Host` header | `PODIMO_PROTOCOL://PODIMO_HOSTNAME` |

So your proxy has to:

- pass the public host name, in `Host` or in `X-Forwarded-Host`;
- send `X-Forwarded-Proto: https`;
- serve podimo-rs at the root of the host name. Episode links always start with `/stream/`, so an address like `https://example.com/podimo/` doesn't work.

[#29](https://github.com/midasvo/podimo-rs/issues/29) tracks support for proxies that can't do this.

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

On a shared instance, also block `/setup` (see [[Security]]). In Caddy, add this line inside the site block:

```caddyfile
	respond /setup* 404
```

In nginx, add this block next to `location /`:

```nginx
    location ^~ /setup {
        return 404;
    }
```

## Check the episode links

Fetch a feed through the proxy and look at the first episode link. curl asks for your Podimo password:

```bash
curl -sS -u 'you@example.com,nl,nl-NL' 'https://podimo.example.com/feed/SHOW_ID.xml?limit=5' | grep -o '<enclosure url="[^"]*/stream/' | head -1
```

It should print `<enclosure url="https://podimo.example.com/stream/`. If it shows `http://` or an internal address, check the headers above. With `LOCAL_CREDENTIALS=true`, leave out `-u` and its value.

## One instance for the internet and your own network

Because episode links follow the address of the request, one instance can serve both your phone through the proxy and a container on your own Docker network, such as Audiobookshelf.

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
