# Certificates

Two certificates can be involved:

1. **The add-on proxy's certificate**, the one your browser sees on port
   5007 (only with `PROXY_TLS=on`, the default).
2. **Actual's certificate**, if Actual itself serves HTTPS with a
   self-signed certificate. The backend has to trust it to read your
   budget.

With a Cloudflare Tunnel or reverse proxy and `PROXY_TLS=off`, neither
applies to the proxy: see
[Cloudflare Tunnel and Reverse Proxies](Cloudflare-Tunnel-and-Reverse-Proxies).

## The default: a self-signed certificate

On first start, if `certs/` has no `tls.crt` and `tls.key`, the proxy
generates a self-signed pair into it. Every new browser warns about it
once; accept it to continue. That's fine on a home network.

The proxy **never overwrites** certificate files that are already there.

## Use a real certificate

To avoid the warning, give the proxy a certificate your browsers already
trust.

### A public name (Let's Encrypt and similar)

From certbot, your router or your NAS:

1. Copy the full chain and the private key into `certs/`.
2. Set the file names in `.env`:
   ```ini
   TLS_CERT_FILE=fullchain.pem
   TLS_KEY_FILE=privkey.pem
   ```
   (Or name the files `tls.crt` and `tls.key` and leave the settings
   alone.)
3. The name you open in the browser must match the certificate.

### A local name (mkcert or your own small CA)

1. Create a certificate for the host name you use, for example with
   [mkcert](https://github.com/FiloSottile/mkcert):
   ```sh
   mkcert -cert-file certs/tls.crt -key-file certs/tls.key budget.home.arpa
   ```
2. Install the CA on your devices (`mkcert -install` on this machine; copy
   the CA to others).

### Apply it

```sh
docker compose restart asset-tracker-proxy
```

Do this after every renewal too. A renewal hook for certbot could run the
same command.

## Actual uses a self-signed certificate

The backend has to trust Actual's certificate to read your budget:

1. Copy Actual's certificate into this folder's `certs/`, for example
   `certs/actual-ca.crt`.
2. Set the path **inside the backend container** in `.env`. Compose
   mounts `ACTUAL_CERT_DIR` (default `./certs`) at `/certs`:
   ```ini
   ACTUAL_CA_CERT=/certs/actual-ca.crt
   ```
3. Make sure the certificate lists the host name used in
   `ACTUAL_SERVER_URL` (with setup A, usually `actual`).
4. Run `docker compose up -d`.

Symptoms when this is missing: the backend log shows
`self-signed certificate` or `unable to verify the first certificate`, and
the backend keeps restarting or the loan screens say *Can't read from
Actual right now*.

## Related settings

| Setting | Default | Meaning |
|---|---|---|
| `PROXY_TLS` | `on` | `off` serves plain HTTP for a tunnel or reverse proxy |
| `ACTUAL_CERT_DIR` | `./certs` | Host folder with the proxy's certificate and key, and Actual's CA cert |
| `TLS_CERT_FILE` / `TLS_KEY_FILE` | `tls.crt` / `tls.key` | File names inside `ACTUAL_CERT_DIR` |
| `ACTUAL_CA_CERT` | empty | Path inside the backend container to Actual's certificate |

Never commit `certs/`; it's in `.gitignore`.
