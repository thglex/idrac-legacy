# Web proxy for iDRACs with old TLS

Some legacy iDRAC firmware only offers SSLv3 and TLS 1.0 on its web interface. Current browsers refuse that connection (Firefox shows `SSL_ERROR_UNSUPPORTED_VERSION`). The optional `idrac1-web` and `idrac2-web` services start an nginx that talks to the iDRAC with the old protocol and serves the page over plain HTTP on `127.0.0.1`.

The proper fix is an iDRAC firmware update, see the Dell release notes of your model. The proxy is a stopgap for units that cannot be updated yet.

## Usage

```
docker compose --profile web-proxy up -d idrac1-web
```

Open `http://127.0.0.1:8081`. The proxy of `idrac1-web` points to `IDRAC1_HOST`; the port is `IDRAC1_PROXY_PORT` in `.env`, and `idrac2-web` works the same way with `IDRAC2_*`. To proxy more iDRACs, copy a service and change its variables.

## Notes

* The proxy does not verify the certificate of the iDRAC (the default certificates are self-signed and often expired) and talks TLS 1.0 with weak ciphers to it. Use it only on a network you control.
* The page is served over plain HTTP, so the login travels in clear text. That is why the port is published on `127.0.0.1` only: do not publish it on another address.
* The proxy only serves the web interface. The virtual console is opened by the iDRAC container, not through the proxy. The Launch Virtual Console button downloads a JNLP file you do not need; it contains a session token, so delete it.
