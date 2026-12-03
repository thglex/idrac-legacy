# iDRAC Legacy dockerized

<img src="https://i.imgur.com/Sg6qYtT.png" alt="Web interface" width="100%" />

*Web interface*

<img src="https://i.imgur.com/LcD0q2a.png" alt="Guacamole" width="100%" />

*Directly connected to VNC via Guacamole*

## About

Allows access to the legacy iDRAC consoles (tested on iDRAC 6 and 7) without installing Java or messing with Java Web Start. Java is only run inside of the container and access is provided via web interface or directly with VNC.

Container is based on [baseimage-gui](https://github.com/jlesage/docker-baseimage-gui) by [jlesage](https://github.com/jlesage)

# Usage

Copy `.env.example` to `.env`, adjust it and start the containers defined in the [docker-compose.yml](docker-compose.yml) of this repository (see [Folder layout](#folder-layout)). The file defines two containers, `idrac1` and `idrac2`; start only the ones you need, for example `docker compose up -d idrac1`. You can also use this command:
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
|`/app`| Libraries downloaded from your iDRAC instance will be stored here. Add a volume to cache those files for a faster container startup. Use a separate folder for each container, see [Folder layout](#folder-layout). | No |
|`/vmedia`| Can be used to allow virtual media to be mounted. | No |
|`/screenshots`| Screenshots taken from the virtual console can be stored here. | No |

Make sure the container user has read & write permission to these folders on the host. [More info here](https://github.com/jlesage/docker-baseimage-gui#usergroup-ids).

## Folder layout

On its first start the container downloads the Java client (`avctKVM.jar`) and the native libraries from your iDRAC and keeps them in `/app`. On the next starts it reuses whatever is already there. These files differ between iDRAC generations and firmware versions, so **each container needs its own `/app` folder**. Sharing one folder between containers that point to different iDRACs made the console fail, because the later containers reused files downloaded from another iDRAC.

Recommended layout, the one `docker-compose.yml` expects:

```
.
├── docker-compose.yml
├── .env                  # your settings, never commit this file
├── app/
│   ├── idrac1/           # libraries downloaded from the first iDRAC
│   └── idrac2/           # libraries downloaded from the second iDRAC
├── media/                # ISO images for virtual media
└── screenshots/          # screenshots taken in the virtual console
```

Create the folders and your settings file, then start the containers:

```
mkdir -p app/idrac1 app/idrac2 media screenshots
cp .env.example .env
chmod 600 .env
docker compose up -d idrac1
```

`APP_PATH`, `MEDIA_PATH` and `SCREENSHOTS_PATH` in `.env` change the base folders. `.env` also holds the host, user, password and ports of each iDRAC.

The application inside the container runs as user and group `1000` by default (`USER_ID` and `GROUP_ID`). If your host user has a different ID (check with `id`), either set `USER_ID` and `GROUP_ID` on the containers to match it, or give the folders to the container user:

```
sudo chown -R 1000:1000 app media screenshots
```

To force a new download of the libraries, for example after an iDRAC firmware update, stop the container and empty its `/app` folder:

```
docker compose stop idrac1
rm -rf app/idrac1/*
docker compose start idrac1
```

## Docker secrets

Instead of the `IDRAC_HOST`, `IDRAC_USER` and `IDRAC_PASSWORD` variables, the container can read the credentials from files mounted at `/run/secrets/`: `idrac_host`, `idrac_user`, `idrac_password` and, optionally, `idrac_port`. When a secret file exists, it takes precedence over the matching environment variable. The values then do not show up in `docker inspect`.

[docker-compose.secrets.example.yml](docker-compose.secrets.example.yml) shows the setup. Create the files next to it (they are listed in `.gitignore`) and start the container:

```
docker compose -f docker-compose.secrets.example.yml up -d
```

Create the files with your editor to keep the password out of your shell history. The container user (`USER_ID`, see [Folder layout](#folder-layout)) must be able to read them.

## Security

The web interface (port 5800) and the VNC server (port 5900) have no login of their own, and the container is already logged in to the iDRAC: **anyone who can reach these ports gets the server console.** The compose files therefore publish them on `127.0.0.1` only. Set `BIND_ADDRESS` in `.env` to listen on another address, and only do that on a network you trust, or behind a VPN or an authenticating reverse proxy. The base image also has password and TLS options, see its [environment variables](https://github.com/jlesage/docker-baseimage-gui#environment-variables).

The image removes the Java security restrictions (`java.security`) so that the Java client can talk to the old TLS versions and algorithms of legacy iDRAC firmware. Use it only against iDRACs on networks you control.

The image is built for `linux/amd64` only.

## Troubleshooting

### Logging in to a legacy iDRAC over SSH

Old iDRAC firmware only offers SSH algorithms that current OpenSSH clients disable, and the connection fails with errors such as `no matching host key type found` or `no matching MAC found`. Enable the old algorithms for that host only, for example in `~/.ssh/config`:

```
Host idrac-legacy
  HostName idrac1.example.org
  User root
  HostKeyAlgorithms +ssh-rsa
  KexAlgorithms +diffie-hellman-group14-sha1
  MACs +hmac-sha1
  Ciphers +aes128-cbc
```

Then run `ssh idrac-legacy`. This combination worked on an iDRAC 7; other firmware versions may need different algorithms. It re-enables weak algorithms, so do not apply it to other hosts.


### Stale Virtual Console session

On an iDRAC 7, a Virtual Console session left open by a client that was closed abruptly stayed active for many hours. The next start showed "A session to this device already exists" and the container kept restarting: the container stops whenever the Java client exits, and `restart: always` starts it again.

Log in over SSH (see above), list the sessions and close the stale one:

```
racadm getssninfo
racadm closessn -i <SSNID>
```

Pick the session of type `Virtual Console`; the IP address column shows where it came from. Avoid `racadm closessn -a`: it closes every session, including other administrators and your own SSH session.

While troubleshooting, set `restart: "no"` on the service to stop the restart loop, which opens a new session on every attempt. Then start the container again.


### Certificate dialog on iDRAC 7

At start the client may ask "The connection to <host> is untrusted. Do you want to run the application?", with a reason such as "Certificate has expired". The default certificate of the iDRAC 7 tested here is self-signed and expired, and its owner does not match the address used to connect, so the client cannot trust it. Click **Run** to continue. If nobody answers, the dialog times out, the client closes and the container stops (and starts again when `restart: always` is set).

### Virtual Media on iDRAC 7

The iDRAC 7 client needs the native library from `avctVMAPI_DLLLinux64.jar`, which the container downloads when the iDRAC serves it. Older versions of this container did not download it and showed "The Virtual Media native library failed to load". That message no longer appears, but the console menu bar of the iDRAC 7 tested here has no Virtual Media entry (the iDRAC 6 tested has one). Virtual Media has not been verified on iDRAC 7.

## Issues & limitations

* ~Libraries are not loaded correctly~
  * ~Causes error message on start~
  * ~"Pass all keystrokes to server", "Single Cursor" and "Virtual Media" is not available until fixed~
* User preferences can't be saved
* VNC starts with default 1024x768 resolution instead of fullscreen
  * Use "View" -> "Full Screen" to work around this issue
* Keyboard layout can't be changed
* Only one iDRAC server can be accessed with a single instance
  * Run multiple containers to work around this issue (e.g. srv1.idrac.example.org, srv2.idrac.example.org), each with its own `/app` folder (see [Folder layout](#folder-layout))
