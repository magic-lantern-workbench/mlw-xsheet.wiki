This page provides information on how to create a Docker build environment for _mlw-xsheet._

# Use Docker Compose (preferred method)

To use the Docker Compose toolchain, do the following:

`````
docker compose up --build
`````

This will create a docker image, _mlw-xsheet-nicegui:latest_, and a container called _nicegui_dev_.

>[!Note]
> Use <CTRL>-C to exit the nicegui_dev container environment.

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
