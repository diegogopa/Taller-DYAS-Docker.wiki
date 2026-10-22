# Reflexión final

## ¿Qué diferencia hay entre una imagen y un contenedor? ¿Y entre un volumen y la capa de escritura del contenedor?

Una **imagen** es una plantilla de solo lectura formada por capas apiladas: sistema base, dependencias, código y configuración. Un **contenedor** es una instancia en ejecución de esa imagen: un proceso aislado que comparte el kernel del anfitrión. De una misma imagen se pueden crear muchos contenedores, como las 5 réplicas de `web` en el taller, y eliminarlos no afecta a la imagen.

Cada contenedor añade encima de la imagen una **capa de escritura** propia, donde queda todo lo que el proceso modifica. Esa capa vive y muere con el contenedor: con `docker rm` (o `--rm`) se pierde. Un **volumen** es almacenamiento gestionado fuera del ciclo de vida del contenedor; en el taller, los datos de Redis en `./data` sobrevivieron a `docker compose down` y el contador siguió desde donde iba. Regla práctica: el contenedor es desechable; lo que debe persistir (bases de datos, archivos subidos) va en un volumen.

## ¿Por qué el orden de las instrucciones del Dockerfile afecta el tiempo de construcción?

Cada instrucción que modifica archivos genera una capa, y Docker reutiliza una capa solo si ella y **todas las anteriores** no cambiaron. Cuando una capa se invalida, todas las siguientes se reconstruyen. Copiando primero `requirements.txt` e instalando dependencias, y después el código, un cambio en `app.py` solo rehace las últimas capas y `pip install` queda en `CACHED`. Con `COPY . .` antes de `pip install`, cualquier cambio en el código obliga a reinstalar todo (ver [[Caché de capas|Cache-de-capas]]). En el proyecto Java pasa lo mismo con `pom.xml` y `src/`: descargar dependencias de Maven es lo más lento, así que va antes de copiar el código.

## ¿Por qué 5 réplicas en una sola máquina no dan alta disponibilidad?

Porque todas comparten los mismos puntos únicos de falla: el hardware, el sistema operativo, el demonio de Docker, la red del equipo, el único Traefik y el único Redis. Si la máquina se apaga o se queda sin memoria, caen las 5 a la vez. Las réplicas sí sirven para repartir carga y tolerar la caída de un proceso individual (Traefik deja de enviarle tráfico si queda `unhealthy`), pero la alta disponibilidad real exige distribuir réplicas en varios nodos o zonas, con un orquestador como Kubernetes, balanceadores redundantes y una base de datos replicada.

## ¿Qué riesgos de seguridad tiene una imagen que corre como `root` o que incluye herramientas de compilación?

- **Corre como `root`:** si un atacante explota una vulnerabilidad de la aplicación, obtiene permisos de administrador dentro del contenedor: puede modificar binarios, instalar herramientas y leer cualquier archivo. Además, ante una vulnerabilidad del *runtime* o una mala configuración (montar `docker.sock`, contenedores `--privileged`, volúmenes del host), ser `root` dentro facilita escapar al anfitrión. Con `USER app` el daño queda acotado.
- **Incluye herramientas de compilación** (JDK, Maven, compiladores, gestores de paquetes): aumentan el tamaño de la imagen y la cantidad de paquetes con posibles vulnerabilidades (más hallazgos en Trivy), y le dan al atacante herramientas para descargar y compilar código malicioso dentro del contenedor. También pueden quedar el código fuente o cachés con información sensible. El Dockerfile *multi-stage* del proyecto lo evita: la imagen final solo lleva el JRE y el `.jar`.

## Conexión con el proyecto

En CampusFix se aplicó lo mismo que en `friendlyhello`: versiones fijas, dependencias antes que el código, `.dockerignore`, usuario sin privilegios y `HEALTHCHECK` sobre un endpoint propio (`/salud`). La diferencia principal fue que el proyecto no usa Spring Boot: el ejemplo del taller no se podía copiar tal cual, porque el `.jar` no trae sus dependencias y no hay Actuator. Hubo que leer cómo arranca la aplicación (`CampusFixApp`, variable `PORT`, endpoint `/salud`) para adaptar el Dockerfile. Eso deja claro que el Dockerfile depende de cómo se empaqueta y se ejecuta cada aplicación.

También se vio que la base de datos H2 en memoria simplifica el Compose (un solo servicio), pero no sirve para producción: los datos se pierden al reiniciar el contenedor y no se pueden escalar réplicas, porque cada una tendría su propia base de datos. Es la misma lección del Paso 6 con Redis: para tener varias réplicas, el estado tiene que vivir fuera de la aplicación (en un volumen o en un servicio aparte). El siguiente paso natural para el Proyecto 3 sería mover la persistencia a PostgreSQL en su propio contenedor, con la cadena de conexión por variables de entorno.
