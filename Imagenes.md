# Imágenes

## Paso 1: hello-world

`hello-world/Dockerfile` parte de `busybox:1.37`, copia el archivo `hello` a la raíz de la imagen y ejecuta `cat /hello` durante la construcción.

![Build de helloapp con el hello impreso](imagenes/01-helloapp-build.png)

## Dockerfile de `friendlyhello`

```dockerfile
FROM python:3.14-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
RUN useradd --system --no-create-home app
USER app
ENV NAME=World
EXPOSE 8000
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --start-interval=2s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/health', timeout=2)"
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "--workers", "2", "app:app"]
```

| Decisión | Por qué |
|----------|---------|
| `python:3.14-slim` con versión fija | La imagen se construye igual hoy y en un año; `slim` reduce tamaño y superficie de ataque. |
| `requirements.txt` antes que el código | La capa de dependencias se reutiliza mientras no cambien las dependencias (ver [[Caché de capas|Cache-de-capas]]). |
| Dependencias con versión fija | `Flask==3.1.3`, `redis==8.1.0`, `gunicorn==26.2.0`: builds reproducibles. |
| `.dockerignore` | Evita enviar al *build context* la carpeta `data/` de Redis, los archivos de Compose, `.git` y cachés de Python. |
| `USER app` | El proceso no corre como `root`; si la aplicación se compromete, el atacante tiene menos permisos. |
| Puerto 8000 | Un usuario sin privilegios no puede abrir puertos menores a 1024. |
| `HEALTHCHECK` sobre `/health` | Docker (y Traefik) saben si la app responde; el endpoint no depende de Redis. |
| `gunicorn` | Servidor de producción; el servidor de Flask es solo para desarrollo. |

## `docker build --check`

![docker build --check sin advertencias](imagenes/02-build-check.png)

## Contenedor en ejecución

`docker run --rm -p 4000:8000 friendlyhello` → la página muestra el *hostname* y que el contador está deshabilitado porque aún no hay Redis.

![Página sin Redis](imagenes/03-sin-redis.png)

`docker ps` muestra el contenedor como `healthy` y `docker exec <id> id` confirma el usuario sin privilegios (`uid=999(app)`):

![healthy y usuario app](imagenes/04-healthy-usuario.png)
