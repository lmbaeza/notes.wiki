# Docker

### Actualizar `restart` de un Contenedor

```shell
docker update --restart unless-stopped CONTAINER_NAME
```

# quay.io

### Subir una imagen a Quay.io

```shell
docker login quay.io
docker push quay.io/USERNAME/IMAGEN_NAME:TAG
```