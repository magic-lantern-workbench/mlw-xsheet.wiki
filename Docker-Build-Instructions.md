This page provides information on how to create a Docker build environment for _mlw-xsheet._

# Use Docker Compose (preferred method)

`docker compose up` is the **development** setup: it merges `compose.override.yaml`, which
builds the `dev` image target, bind-mounts the working tree, and auto-reloads on edits.

To use the Docker Compose toolchain for development, do the following:

`````
docker compose build --no-cache
docker compose up -d
`````

This will create a docker image, _mlw-xsheet:dev_, and a container called _nicegui_dev_.

## Stopping Docker Containers

To stop using the development environment, use

`````
docker compose down
`````

To also remove the volumes, do the following

`````
docker compose down --rmi all --volumes --remove-orphans
`````

## Start Web GUI

Open _http://localhost:8080_ in a Web Browser.

# Docker Product Deployment

For a **production** container (non-root, read-only filesystem, no auto-reload, healthcheck,
restart policy, HTTPS), use `compose.prod.yaml` instead of the override:

```
MLW_DOMAIN=xsheet.example.com docker compose -f compose.yaml -f compose.prod.yaml up -d --build
```
>[!Note]
> Replace xsheet.example.com with the domain name where the production image will be deployed.

Production serves the app over **HTTPS** through a [Caddy](https://caddyserver.com/) reverse
proxy (see [`Caddyfile`](Caddyfile)). The app's own port isn't published, and HTTP on port 80
redirects to HTTPS on 443.

- **Public domain:** set `MLW_DOMAIN` to a hostname whose DNS points at the server, with ports
  80 and 443 reachable from the internet. Caddy gets and renews a Let's Encrypt certificate
  automatically.
- **Local or internal:** leave `MLW_DOMAIN` unset (it defaults to `localhost`) or use an
  internal name. Caddy then issues a certificate from its own local CA, which browsers warn
  about unless you trust that CA. You can copy it out with
  `docker compose -f compose.yaml -f compose.prod.yaml cp caddy:/data/caddy/pki/authorities/local/root.crt .`
- `MLW_HTTP_PORT` and `MLW_HTTPS_PORT` change the host ports (default `80`/`443`). Let's Encrypt
  needs the defaults.
- Certificates are kept in the `caddy-data` volume, so don't delete it between deploys.

In production, the file dialogs open in `/data`, a named volume (`xsheet-data`), rather than
the app directory. The bundled schemas in `xml/` are still found by auto-detection. The server
reads these environment variables: `MLW_DATA_DIR` (file dialog root; defaults to the working
directory), `MLW_PORT` (default `8080`), `MLW_HOST` (default `0.0.0.0`), and `MLW_RELOAD`
(`1`/`0`), `MLW_STORAGE_SECRET` (signs the per-user settings cookie), and
`NICEGUI_STORAGE_PATH` (where per-user settings are saved; `/state` in production).
`MLW_IMAGE` and `MLW_TAG` set the image name and tag, and `MLW_HOST_PORT` sets the host port in
development.

Production requires `MLW_STORAGE_SECRET`. Generate it once and keep it in `.env` (git-ignored),
which compose reads automatically. Changing it signs everyone out of their saved settings.

```
echo "MLW_STORAGE_SECRET=$(openssl rand -hex 32)" >> .env
```

To put the example documents in the production data volume:

```
docker compose -f compose.yaml -f compose.prod.yaml cp examples/. xsheet:/data
docker compose -f compose.yaml -f compose.prod.yaml exec -u root xsheet chown -R app:app /data
```

>[!Note]
> Before you deploy, add **MLW_STORAGE_SECRET** to .env on the server; the production stack won't start without it.

