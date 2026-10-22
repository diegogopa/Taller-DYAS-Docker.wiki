# Caché de capas

## Evidencia de `CACHED`

Se cambió `Hello` por `Hola` en `app.py` y se reconstruyó con `docker build --progress=plain -t friendlyhello .`. El paso `RUN pip install` aparece como `CACHED` porque `requirements.txt` no cambió; solo se rehízo desde `COPY . .` en adelante.

![RUN pip install en CACHED](imagenes/05-cached.png)

## Comparación con el orden alternativo

Se probó un Dockerfile con `COPY . .` **antes** de `RUN pip install` y se volvió a cambiar `app.py`.

| Orden del Dockerfile | Tiempo de rebuild tras cambiar `app.py` | ¿`pip install` en caché? |
|----------------------|------------------------------------------|---------------------------|
| `COPY requirements.txt` → `pip install` → `COPY . .` | **1.7 s** | Sí |
| `COPY . .` → `pip install` | **5.3 s** (3.4 s solo en `pip install`) | No: se reinstalan todas las dependencias |

![Rebuild con el orden correcto](imagenes/06a-orden-correcto.png)

![Rebuild con el orden alternativo](imagenes/06b-orden-alternativo.png)

Con el orden alternativo el build tardó unas 3 veces más por un cambio de una línea en `app.py`. En un proyecto con muchas dependencias (por ejemplo, Maven) la diferencia es de minutos.

**Conclusión:** cada instrucción genera una capa y, cuando una capa cambia, todas las siguientes se invalidan. Si el código se copia antes de instalar dependencias, cualquier cambio en el código invalida la instalación y se descargan de nuevo todos los paquetes. Por eso lo que cambia poco va primero y lo que cambia mucho va al final.
