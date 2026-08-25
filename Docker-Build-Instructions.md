This pages provides information on how to create a Docker build environment for mlw-xsheet.

# Build the image

`````
docker build -t nicegui-dev .
`````

# Run the container with live code mounting

`````
docker run -it --rm -p 8080:8080 -v $(pwd):/app nicegui-dev
`````
