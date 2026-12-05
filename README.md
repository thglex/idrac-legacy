# iDRAC Legacy dockerized

<img src="https://i.imgur.com/Sg6qYtT.png" alt="Web interface" width="100%" />

*Web interface*

<img src="https://i.imgur.com/LcD0q2a.png" alt="Guacamole" width="100%" />

*Directly connected to VNC via Guacamole*

## About

Allows access to the legacy iDRAC consoles (tested on iDRAC 6 and 7) without installing Java or messing with Java Web Start. Java is only run inside of the container and access is provided via web interface or directly with VNC.

Container is based on [baseimage-gui](https://github.com/jlesage/docker-baseimage-gui) by [jlesage](https://github.com/jlesage)

# Usage

Copy `.env.example` to `.env`, adjust it and start the containers defined in the [docker-compose.yml](docker-compose.yml) of this repository (see [Folder layout](docs/folder-layout.md)). The file defines two containers, `idrac1` and `idrac2`; start only the ones you need, for example `docker compose up -d idrac1`. You can also use this command:
```
docker run -d \
  -p 127.0.0.1:5800:5800 \
  -p 127.0.0.1:5900:5900 \
  -e IDRAC_HOST=idrac1.example.org \
  -e IDRAC_USER=root \
  -e IDRAC_PASSWORD=change_me \
  thglex/idrac-legacy
```
The web interface will be available on port 5800 while the VNC server can be accessed on 5900. Startup might take a few seconds while the Java libraries are downloaded. You can add a volume on /app if you would like to cache them.

## Configuration

| Variable       | Description                                  | Required |
|----------------|----------------------------------------------|----------|
|`IDRAC_HOST`| Host for your iDRAC instance. Make sure your instance is reachable with https://<IDRAC_HOST>. See IDRAC_PORT for using custom ports. HTTPS is always used. | Yes |
|`IDRAC_USER`| Username for your iDRAC instance. | Yes |
|`IDRAC_PASSWORD`| Password for your iDRAC instance. The factory default of iDRAC 6 and 7 is user `root` with password `calvin`; change it. | Yes |
|`IDRAC_PORT`| The optional port for the web interface. (443 by default) | No |
|`IDRAC_KEYCODE_HACK`| If you have issues with keyboard input, try setting this to ``true``. See [here](https://github.com/anchor/idrac-kvm-keyboard-fix) for more infos. | No |
|`VIRTUAL_ISO`| Filename of iso located within /vmedia to automount | No |

**For advanced configuration options please take a look [here](https://github.com/jlesage/docker-baseimage-gui#environment-variables).**

## Volumes

| Path       | Description                                  | Required |
|------------|----------------------------------------------|----------|
|`/app`| Libraries downloaded from your iDRAC instance will be stored here. Add a volume to cache those files for a faster container startup. Use a separate folder for each container, see [Folder layout](docs/folder-layout.md). | No |
|`/vmedia`| Can be used to allow virtual media to be mounted. | No |
|`/screenshots`| Screenshots taken from the virtual console can be stored here. | No |

Make sure the container user has read & write permission to these folders on the host. [More info here](https://github.com/jlesage/docker-baseimage-gui#usergroup-ids).

## Documentation

* [Folder layout](docs/folder-layout.md): recommended folders, permissions and why each container needs its own `/app` folder
* [Docker secrets](docs/docker-secrets.md): pass the iDRAC credentials as files instead of environment variables
* [Troubleshooting](docs/troubleshooting.md): SSH to legacy iDRACs, stale sessions, the certificate dialog and Virtual Media
* [Security](docs/security.md): exposure of the console, Java security restrictions and sharing a container with a team
* [Web proxy](docs/web-proxy.md): open the web interface of iDRACs that only speak old TLS
* [Legacy iDRAC](docs/legacy-idrac.md): TLS, firmware updates and certificates of iDRAC 6 and 7

## Security

The console has no login: **anyone who can reach ports 5800 and 5900 gets the server console.** The compose files therefore publish them on `127.0.0.1` only. The image also runs Java without security restrictions to talk to legacy iDRAC firmware, so use it only against iDRACs on networks you control. See [docs/security.md](docs/security.md) for the details and for sharing a container with a team.

The image is built for `linux/amd64` only.

## Issues & limitations

* ~Libraries are not loaded correctly~
  * ~Causes error message on start~
  * ~"Pass all keystrokes to server", "Single Cursor" and "Virtual Media" is not available until fixed~
* User preferences can't be saved
* VNC starts with default 1024x768 resolution instead of fullscreen
  * Use "View" -> "Full Screen" to work around this issue
* Keyboard layout can't be changed
* Only one iDRAC server can be accessed with a single instance
  * Run multiple containers to work around this issue (e.g. srv1.idrac.example.org, srv2.idrac.example.org), each with its own `/app` folder (see [Folder layout](docs/folder-layout.md))
