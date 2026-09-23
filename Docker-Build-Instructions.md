This page provides information on how to create a Docker build environment for _mlw-xsheet._

# Use Docker Compose (preferred method)

To use the Docker Compose toolchain, do the following:

`````
docker compose build --no-cache
docker compose up -d
`````

This will create a docker image, _mlw-xsheet-nicegui:latest_, and a container called _nicegui_dev_.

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

# Docker Product Deployment

To build a  Docker image ready for distribution, use these instructions.

