# Docker secrets

Instead of the `IDRAC_HOST`, `IDRAC_USER` and `IDRAC_PASSWORD` variables, the container can read the credentials from files mounted at `/run/secrets/`: `idrac_host`, `idrac_user`, `idrac_password` and, optionally, `idrac_port`. When a secret file exists, it takes precedence over the matching environment variable. The values then do not show up in `docker inspect`.

[docker-compose.secrets.example.yml](../docker-compose.secrets.example.yml) shows the setup. Create the files next to it (they are listed in `.gitignore`) and start the container:

```
docker compose -f docker-compose.secrets.example.yml up -d
```

Create the files with your editor to keep the password out of your shell history. The container user (`USER_ID`, see [Folder layout](folder-layout.md)) must be able to read them.
