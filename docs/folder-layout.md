# Folder layout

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
