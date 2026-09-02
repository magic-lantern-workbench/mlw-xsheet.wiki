This page provides information on how to create a Docker build environment for _mlw-xsheet._

# Build the image

`````
docker build -t nicegui-dev .
`````

This will build the image, _nicegui-dev:latest_.

## Run the container with live code mounting

`````
docker run -it --rm -p 8080:8080 -v $(pwd):/app nicegui-dev
`````

# Use Docker Compose (preferred)

To use the Docker Compose toolchain, do the following:

`````
docker compose up --build
`````

This will create a docker container called _nicegui_dev_.

# Start Web GUI

Open _http://localhost:8080_ in a Web Browser.