# Security

## The console has no login

The web interface (port 5800) and the VNC server (port 5900) have no login of their own, and the container is already logged in to the iDRAC: **anyone who can reach these ports gets the server console.** The compose files therefore publish them on `127.0.0.1` only. Set `BIND_ADDRESS` in `.env` to listen on another address, and only do that on a network you trust, or behind a VPN or an authenticating reverse proxy. Do not rely on a host firewall alone: published container ports can bypass host firewall rules in some setups, so bind to a specific address.

## Java security restrictions

The image removes the Java security restrictions (`java.security`) so that the Java client can talk to the old TLS versions and algorithms of legacy iDRAC firmware. Use it only against iDRACs on networks you control.

## Sharing a container with a team

When a team needs the console of several legacy iDRACs, run one container per iDRAC on a central host instead of asking everyone to run their own. [docker-compose.shared.example.yml](../docker-compose.shared.example.yml) shows the setup:

* The web interface is served over HTTPS (`SECURE_CONNECTION=1`) behind the login page of the base image (`WEB_AUTHENTICATION=1`, with `WEB_USER` and `WEB_PASSWORD` from `.env`).
* Only the web port is published; the VNC port is not.
* `/config` is a volume, so the generated certificate is kept and can be replaced by your own. The browser warns about the self-signed certificate until you do. See the [base image documentation](https://github.com/jlesage/docker-baseimage-gui#environment-variables) for the login and certificate options.

Things to know before doing this:

* Everyone who opens the same container shares one console session: same screen and same keyboard. It uses a single Virtual Console session on the iDRAC, which also saves sessions when the iDRAC allows only a few.
* Anyone with the web login controls the server as the iDRAC user set in `.env`, and the iDRAC logs a single user and IP. For a per-person audit trail, put a reverse proxy with individual authentication in front.
* Environment variables are visible with `docker inspect`. To keep the iDRAC credentials out of them, use [Docker secrets](docker-secrets.md).
