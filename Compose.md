# Docker Compose

`friendlyhello/docker-compose.yaml` define dos servicios:

- **web:** se construye con el Dockerfile (`build: .`) y publica `4000:8000`.
- **redis:** imagen `redis:8.8` con persistencia (`--appendonly yes`) en el volumen `./data:/data` y un *healthcheck* con `redis-cli ping`.

`depends_on` con `condition: service_healthy` hace que `web` arranque solo cuando Redis responde, no apenas se crea su contenedor. Ambos servicios comparten la red de Compose, por eso la app encuentra a Redis por el nombre `redis`.

```bash
docker compose up -d --build
docker compose ps
```

## Contador de visitas funcionando

La página ya muestra `Hola` (cambio del Paso 4) y el contador de visitas, que se guarda en Redis.

![Contador de visitas aumentando](imagenes/07-contador.png)

## `docker compose ps`

![docker compose ps](imagenes/08-compose-ps.png)

La carpeta `data/` queda excluida del repositorio con `.gitignore` y del *build context* con `.dockerignore`.
