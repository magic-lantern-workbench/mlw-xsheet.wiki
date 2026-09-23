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
restart policy), use `compose.prod.yaml` instead of the override:

```
docker compose -f compose.yaml -f compose.prod.yaml up -d --build
```

In production, the file dialogs open in `/data`, a named volume (`xsheet-data`), rather than
the app directory. The bundled schemas in `xml/` are still found by auto-detection. The server
reads these environment variables: `MLW_DATA_DIR` (file dialog root; defaults to the working
directory), `MLW_PORT` (default `8080`), `MLW_HOST` (default `0.0.0.0`), and `MLW_RELOAD`
(`1`/`0`). On the host side, `MLW_HOST_PORT`, `MLW_IMAGE`, and `MLW_TAG` set the published
port and the image name and tag.

