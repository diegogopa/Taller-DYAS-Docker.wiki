# Taller de Docker

**Curso:** Diseño y Arquitectura de Software – Universidad de La Sabana (2026)

## Integrantes

| Nombre | Correo institucional |
|--------|----------------------|
| Diego Gomez | diegogopa@unisabana.edu.co |

> El taller se realizó de forma individual.

## Propósito

Aprender a crear imágenes propias, ejecutar contenedores y componer aplicaciones de varios servicios con Docker y Docker Compose. Se contenerizó una aplicación web en Python (Flask) que cuenta visitas en Redis, se escaló a 5 réplicas detrás del balanceador Traefik, se publicó la imagen en Docker Hub y, por último, se aplicó lo aprendido a la aplicación Java del proyecto (CampusFix) con un Dockerfile *multi-stage*.

**Repositorios:**

- Taller: https://github.com/diegogopa/Taller-DYAS-Docker
- Proyecto (CampusFix contenerizado): https://github.com/diegogopa/Proyecto-Docker
- Imagen publicada: https://hub.docker.com/r/diegogopa/friendlyhello

## Contenido

1. [[Imágenes|Imagenes]]
2. [[Caché de capas|Cache-de-capas]]
3. [[Compose]]
4. [[Balanceo de carga|Balanceo-de-carga]]
5. [[Registro]]
6. [[Proyecto]]
7. [[Reflexión final|Reflexion-final]]
