# Balanceo de carga con Traefik

`friendlyhello/docker-compose.traefik.yaml` agrega **Traefik v3.7** como balanceador:

- `web` **ya no publica puertos**: solo Traefik recibe tráfico externo (puerto 4000).
- Traefik descubre las réplicas por las *labels* del servicio `web` (regla `Host(\`localhost\`)`, puerto 8000).
- Solo envía tráfico a réplicas `healthy`, gracias al `HEALTHCHECK` del Dockerfile.

```bash
docker compose -f docker-compose.traefik.yaml up -d --build --scale web=5
docker compose -f docker-compose.traefik.yaml ps
```

## 5 réplicas en ejecución

![5 réplicas healthy](imagenes/09-replicas.png)

## Hostnames distintos

Al recargar `http://localhost:4000` cada petición la atiende una réplica distinta; el contador sigue aumentando porque todas comparten el mismo Redis.

| Captura | Hostname |
|---------|----------|
| ![réplica 1](imagenes/10-hostname-1.png) | `0ddfe583a9da` (Visits: 6) |
| ![réplica 2](imagenes/11-hostname-2.png) | `600cefef5afb` (Visits: 7) |
| ![réplica 3](imagenes/12-hostname-3.png) | `0eaf30fdbb04` (Visits: 9) |

Cada petición la atendió una réplica distinta y el contador siguió subiendo (6 → 7 → 9): las 5 réplicas comparten el mismo Redis. Los *hostnames* coinciden con la columna `CONTAINER ID` de `docker ps`.

En el dashboard, el servicio `web@docker` aparece como `loadbalancer` con **5 servidores**.

## Dashboard de Traefik

![Dashboard de Traefik en localhost:8080](imagenes/13-traefik-dashboard.png)

> Las 5 réplicas corren en la misma máquina: es una demostración de balanceo, no de alta disponibilidad. `--api.insecure=true` y el montaje de `docker.sock` solo son aceptables en pruebas locales.
