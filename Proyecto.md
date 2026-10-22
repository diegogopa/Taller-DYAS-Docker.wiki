# Dockerfile del proyecto

Proyecto: **CampusFix**, sistema de gestión de incidencias universitarias (arquitectura hexagonal, Java 21 + Maven).

- Repositorio original del equipo: https://github.com/Jcstevez/CampusFix
- Repositorio con la contenerización: **https://github.com/diegogopa/Proyecto-Docker** (archivos `Dockerfile`, `.dockerignore`, `docker-compose.yml` y `.env.example`)

## Diferencias con el ejemplo del taller

El ejemplo de la Parte 4 está pensado para Spring Boot. CampusFix no usa Spring Boot, así que el Dockerfile se adaptó:

| Ejemplo del taller (Spring Boot) | CampusFix |
|----------------------------------|-----------|
| `spring-boot-maven-plugin` genera un `.jar` con todas sus dependencias | El `.jar` normal no trae dependencias: se copian a `lib/` con `mvn dependency:copy-dependencies` y se arranca con `java -cp "app.jar:lib/*" com.campusfix.bootstrap.CampusFixApp` |
| Healthcheck en `/actuator/health/readiness` | Healthcheck en `GET /salud`, el endpoint propio de la aplicación (responde `{"estado":"ok"}`) |
| Compose con PostgreSQL | Compose con **un solo servicio**: CampusFix usa H2 embebido en memoria, dentro del mismo proceso. No hay contenedor de base de datos y los datos se pierden al reiniciar |
| — | `-Djava.awt.headless=true`, porque la librería ZXing (códigos QR) usa `java.awt` y el contenedor no tiene pantalla |

## Dockerfile *multi-stage*

```dockerfile
# syntax=docker/dockerfile:1

# Etapa 1: compilar con Maven (las pruebas ya corren en el pipeline de CI con mvn verify)
FROM maven:3.9.16-eclipse-temurin-21-noble AS build
WORKDIR /src
COPY pom.xml .
RUN --mount=type=cache,target=/root/.m2 mvn -B -ntp -q dependency:go-offline
COPY src ./src
# CampusFix no es Spring Boot: el .jar no trae sus dependencias, así que se copian aparte a lib/
RUN --mount=type=cache,target=/root/.m2 mvn -B -ntp -q package -DskipTests \
 && mvn -B -ntp -q dependency:copy-dependencies -DincludeScope=runtime -DoutputDirectory=/out/lib \
 && cp target/campusfix-*.jar /out/app.jar

# Etapa 2: imagen final solo con el JRE, el .jar y sus librerías
FROM eclipse-temurin:21.0.12.1_1-jre-noble
RUN groupadd --system app && useradd --system --gid app --no-create-home app
WORKDIR /app
COPY --from=build --chown=app:app /out/lib ./lib
COPY --from=build --chown=app:app /out/app.jar app.jar
USER app
ENV PORT=8080
EXPOSE 8080

# CampusFix expone GET /salud; no depende de servicios externos
HEALTHCHECK --interval=10s --timeout=3s --start-period=30s --retries=5 \
  CMD curl -fsS http://localhost:8080/salud || exit 1

# La JVM usa como máximo el 75 % de la memoria del contenedor; headless porque ZXing usa java.awt
ENTRYPOINT ["java", "-XX:MaxRAMPercentage=75", "-Djava.awt.headless=true", \
            "-cp", "/app/app.jar:/app/lib/*", "com.campusfix.bootstrap.CampusFixApp"]
```

| Elemento | Explicación |
|----------|-------------|
| `AS build` / `COPY --from=build` | La etapa 1 tiene JDK y Maven; la imagen final solo lleva el JRE, el `.jar` y sus librerías. Maven y el código fuente no llegan a la imagen final. |
| `COPY pom.xml` antes de `COPY src` | Las dependencias se descargan en una capa propia que se reutiliza mientras el `pom.xml` no cambie. |
| `--mount=type=cache,target=/root/.m2` | Caché de BuildKit para el repositorio de Maven entre *builds*. |
| `-DskipTests` | Las pruebas (unitarias, de integración y de arquitectura) se ejecutan con `mvn verify` en CI, no al construir la imagen. |
| Versiones completas de las imágenes base | `maven:3.9.16-eclipse-temurin-21-noble` y `eclipse-temurin:21.0.12.1_1-jre-noble`: el mismo Dockerfile produce la misma imagen cualquier día. |
| `USER app` | La aplicación corre con un usuario sin privilegios (`uid=999`). |
| `ENV PORT=8080` | CampusFix lee el puerto de la variable de entorno `PORT`. |
| `-XX:MaxRAMPercentage=75` | La JVM respeta el límite de memoria del contenedor. |

## `.dockerignore`

```text
target/
.git/
.github/
.idea/
.vscode/
.settings/
.classpath
.project
*.md
docs/
perf/
.env
.env.*
docker-compose*.yml
Dockerfile
.dockerignore
```

Además de los archivos del IDE y de `target/`, se excluyen `docs/` y `perf/` (documentación y pruebas de carga), que no hacen falta para compilar.

## Docker Compose

```yaml
name: campusfix

services:
  app:
    build: .
    image: campusfix:dev
    ports:
      - "${APP_PORT:-8080}:8080"
    environment:
      PORT: 8080
    restart: unless-stopped
```

El puerto del equipo se configura con `APP_PORT` en un archivo `.env` (hay un `.env.example` en el repositorio, y `.env` se agregó al `.gitignore`).

```powershell
cp .env.example .env
docker compose up -d --build
docker compose ps
docker compose exec app id
```

## Aplicación corriendo en un contenedor

Pantalla web de CampusFix en http://127.0.0.1:8080/:

![Aplicación del proyecto en el contenedor](imagenes/17-proyecto.png)

Endpoint de salud que usa el `HEALTHCHECK`:

![GET /salud](imagenes/17b-proyecto-salud.png)

El contenedor aparece como `(healthy)`:

![docker compose ps del proyecto](imagenes/18-proyecto-ps.png)

Y corre con un usuario sin privilegios:

![Usuario del contenedor](imagenes/19-proyecto-usuario.png)
