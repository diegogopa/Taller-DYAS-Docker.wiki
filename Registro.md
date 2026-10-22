# Publicación en un registro

Imagen publicada en Docker Hub: **https://hub.docker.com/r/diegogopa/friendlyhello**

```powershell
docker login -u diegogopa          # con un Personal Access Token, no con la contraseña
docker build -t diegogopa/friendlyhello:0.1.0 -t diegogopa/friendlyhello:latest .
docker push diegogopa/friendlyhello:0.1.0
docker push diegogopa/friendlyhello:latest
```

Las dos etiquetas apuntan a la misma imagen (mismo *digest*). En el segundo `push` todas las capas aparecieron como `already exists`: no se volvió a subir nada.

![Repositorio en Docker Hub con las etiquetas 0.1.0 y latest](imagenes/14-docker-hub.png)

## Ejercicio 1: usar la imagen publicada

`friendlyhello/docker-compose.hub.yaml` reemplaza `build: .` por `image: ${DOCKERHUB_USER}/friendlyhello:0.1.0`. Antes se borró la copia local de la imagen para que Compose tuviera que **descargarla** de Docker Hub:

```powershell
docker rmi diegogopa/friendlyhello:0.1.0
$env:DOCKERHUB_USER="diegogopa"
docker compose -f docker-compose.hub.yaml up -d
```

La salida muestra `Image diegogopa/friendlyhello:0.1.0 Pulled` y el servicio `web` corriendo con esa imagen como `(healthy)`.

![Compose con la imagen publicada](imagenes/15-ejercicio1.png)

## Ejercicio 2: usar la imagen de otra persona

El taller se hizo de forma individual, así que no había una imagen de un compañero del equipo. Se usó una imagen pública de otro usuario de Docker Hub hecha con el mismo tutorial: **https://hub.docker.com/r/ianch/friendlyhello** (etiqueta `v1`).

`friendlyhello/docker-compose.companero.yaml` usa `image: ${COMPANERO_USER}/friendlyhello:v1`. Como esa imagen es de la versión antigua del tutorial y escucha en el puerto 80, el puerto se publica como `4000:80`.

```powershell
$env:COMPANERO_USER="ianch"
docker compose -f docker-compose.companero.yaml up -d
```

![Compose con la imagen de otro usuario](imagenes/16a-ejercicio2-ps.png)

![Página de la imagen de otro usuario](imagenes/16b-ejercicio2-web.png)

Observaciones al compararla con la imagen propia:

- Muestra `Hello World!`: es otro código, sin el cambio a `Hola` del Paso 4.
- No tiene `HEALTHCHECK`: en `docker compose ps` no aparece `(healthy)`.
- Ejecuta `python app.py`, el servidor de desarrollo de Flask, en lugar de gunicorn, y escucha en el puerto 80 (lo que en la práctica implica correr como `root`).
- El contador siguió en 11, desde las visitas anteriores: se cambió la imagen de la aplicación, pero los datos de Redis persistieron en la carpeta `data/` (volumen).
