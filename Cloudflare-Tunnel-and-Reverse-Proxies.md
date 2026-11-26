# Cloudflare Tunnel and Reverse Proxies

Many people reach Actual from outside their home through a **Cloudflare
Tunnel**: `cloudflared` sends a public name such as `budget.example.com` to
Actual on the home server (for example `http://192.0.2.10:5006`), and
Cloudflare handles the HTTPS certificate. The same goes for your own
reverse proxy (Caddy, Traefik, Nginx Proxy Manager) or Tailscale Serve.

That works with the add-on too. Only two things change:

1. The tunnel points at the **add-on's port (5007)** instead of Actual's.
2. You tell the add-on that something in front already handles HTTPS
   (`PROXY_TLS=off`), or tell the tunnel not to verify the add-on's
   self-signed certificate.

```
 browser ──HTTPS──▶ Cloudflare ──tunnel──▶ cloudflared ──▶ add-on proxy :5007 ──▶ Actual :5006
                    (certificate)                              │
                                                               └──▶ tracker backend ──▶ Actual
```

Everything still goes through the one public name: Actual, the Loans
screens and the tracker's API. Actual itself doesn't change.

## 1. Point the backend at Actual on your network

Not at the public name. Use the same address your tunnel uses for Actual
today. For an Actual on this machine on plain HTTP, with setup A:

```ini
ACTUAL_SERVER_URL=http://actual:5006
ACTUAL_UPSTREAM=http://actual:5006
```

If Actual runs on another machine, use its address, for example
`http://192.0.2.10:5006`.

> **Don't** use `https://budget.example.com` here. Every request would
> leave your network and come back, and if the name is protected by
> Cloudflare Access, the backend gets a login page instead of your budget.

## 2. Pick how the tunnel talks to the add-on

| | Use it if | In `.env` | Tunnel service |
|---|---|---|---|
| **Plain HTTP** (recommended) | You open Actual only through the Cloudflare name. | `PROXY_TLS=off` | `http://<this-machine>:5007` |
| **HTTPS** | You also want to open `https://<this-machine>:5007` at home. | `PROXY_TLS=on` (the default) | `https://<this-machine>:5007`, with **No TLS Verify** on |

`<this-machine>` is the address `cloudflared` uses to reach the add-on:
`localhost` when `cloudflared` runs on this machine as a system service (or
in Docker with host networking), otherwise this machine's network address,
such as `192.0.2.10`.

**Lock the port down with plain HTTP.** When `cloudflared` runs on this
machine, also set:

```ini
PROXY_PORT=127.0.0.1:5007
```

so only this machine can reach the port. Actual refuses to run on plain
`http://` addresses other than `localhost` anyway, so with `PROXY_TLS=off`
you always open it through the Cloudflare name.

## 3. Apply it

```sh
docker compose up -d
docker compose logs asset-tracker-proxy
```

The proxy log says `TLS: off` or `TLS: on`.

## 4. Change the tunnel

### In the Cloudflare dashboard

Open *Zero Trust → Networks → Tunnels*, pick your tunnel, and edit the
public hostname you use for Actual (Cloudflare also calls it a *published
application route*):

- **Plain HTTP:** set the service type to `HTTP` and the URL to
  `<this-machine>:5007`.
- **HTTPS:** set the type to `HTTPS` and the URL to `<this-machine>:5007`,
  then under *Additional application settings → TLS* turn on **No TLS
  Verify**. The add-on's certificate is self-signed; the part you see in
  the browser is still Cloudflare's certificate.

### In a `config.yml`

Change the service of Actual's hostname, then restart `cloudflared`:

```yaml
ingress:
  - hostname: budget.example.com
    service: http://localhost:5007        # plain HTTP
    # or, with PROXY_TLS=on:
    # service: https://localhost:5007
    # originRequest:
    #   noTLSVerify: true
  - service: http_status:404
```

## 5. Open it

Open `https://budget.example.com`, log in as usual, and **Loans** is in the
sidebar. If it isn't, hard-reload once (Ctrl+Shift+R / Cmd+Shift+R):
Actual's page may be cached from before.

## Good to know

- **Cloudflare Access** keeps working. It's one address, so the login
  Cloudflare gives your browser also covers the Loans screens.
- **The summary endpoint** is on the public name too once `SUMMARY_TOKEN`
  is set, so use a long random token. A dashboard at home should call the
  add-on on your network instead (`http://192.0.2.10:5007/...` with plain
  HTTP); Cloudflare Access would block it on the public name.
- **Rocket Loader**: if it's turned on for your domain and Loans never
  appears, turn it off for this hostname. It changes how pages load their
  scripts.

## Other reverse proxies

Caddy, Traefik, Nginx Proxy Manager and similar work the same way:

- Point the proxy at `http://<this-machine>:5007` with `PROXY_TLS=off`
  (or at `https://...` with certificate checks off and `PROXY_TLS=on`).
- Keep **WebSocket support on**, as for Actual.
- Let it pass `X-Forwarded-Proto` along.

Example Caddyfile:

```
budget.example.com {
    reverse_proxy 192.0.2.10:5007
}
```

## Common mistakes

| Symptom | Cause | Fix |
|---|---|---|
| `502 Bad Gateway` from Cloudflare | Tunnel type doesn't match `PROXY_TLS` | `HTTP` with `PROXY_TLS=off`; `HTTPS` + No TLS Verify with `PROXY_TLS=on` |
| `502` with `PROXY_PORT=127.0.0.1:5007` | `cloudflared` runs elsewhere or in Docker without host networking | Set `PROXY_PORT=5007` and use this machine's network address |
| Blank page or "needs HTTPS" on `http://<this-machine>:5007` | Actual won't run on plain HTTP except `localhost` | Open it through the Cloudflare name, or set `PROXY_TLS=on` |
| No Loans tab | Tunnel still points at 5006, or a cached page | Point it at 5007; hard-reload |

More in [Troubleshooting](Troubleshooting).
