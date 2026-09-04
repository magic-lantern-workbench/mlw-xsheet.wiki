This page provides information on how to create a Docker build environment for _mlw-xsheet._

# Use Docker Compose (preferred method)

To use the Docker Compose toolchain, do the following:

`````
docker compose build --no-cache
docker compose up -d
`````

This will create a docker image, _mlw-xsheet-nicegui:latest_, and a container called _nicegui_dev_.

If successful, you should see something like

`````
nicegui_dev  | INFO:     Will watch for changes in these directories: ['/app']
nicegui_dev  | INFO:     Uvicorn running on http://0.0.0.0:8080 (Press CTRL+C to quit)
nicegui_dev  | INFO:     Started reloader process [1] using WatchFiles
nicegui_dev  | INFO:     Started server process [11]
nicegui_dev  | INFO:     Waiting for application startup.
nicegui_dev  | INFO:     Application startup complete.
`````

>[!Note]
> Use Ctrl+C to exit the nicegui_dev container environment.

## Stopping Docker Containers

`````
docker compose down --rmi all --volumes --remove-orphans
`````

## Start Web GUI

Open _http://localhost:8080_ in a Web Browser.

# Standalone Docker Build

`````
docker build -t nicegui-dev .
`````

This will build the image, _nicegui-dev:latest_.

## Run the container with live code mounting

`````
docker run -it --rm -p 8080:8080 -v $(pwd):/app nicegui-dev
`````
