# ACTIVIDADES – APE9 (Respuestas y comandos para el informe)

## 1. Escribir un Dockerfile multi-stage que separe la etapa de compilación de la de ejecución y reduzca el tamaño de la imagen final.

**Dockerfile (ya incluido en el repositorio):**

```dockerfile
# Etapa 1: compilación con Maven + JDK 21
FROM maven:3.9.6-eclipse-temurin-21 AS builder

WORKDIR /app
COPY pom.xml .
COPY src ./src

RUN mvn -B package -dSkipTests          # builda el proyecto (saltea pruebas)

# Etapa 2: imagen de runtime mínima (solo JRE)
FROM eclipse-temurin:21-jre-jammy

WORKDIR /app
COPY --from=builder /app/target/spring-boot-postgresql-jpa-hibernate-rest-api-demo-0.0.1-SNAPSHOT.jar app.jar

EXPOSE 8080

ENV SPRING_DATASOURCE_URL=jdbc:postgresql://db:5432/mydb
ENV SPRING_DATASOURCE_USERNAME=admin
ENV SPRING_DATASOURCE_PASSWORD=secret

ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

**¿Por qué reduce el tamaño?**
- La etapa `builder` trae el JDK y Maven (pesa ~600 MB‑1 GB).
- La etapa final parte de `eclipse-temurin:21-jre-jammy`, que contiene **solo el tiempo de ejecución** de Java, sin herramientas de compilación ni fuentes. El resultado suele estar en **150 MB o menos**, una reducción de hasta un 85 %.

---

## 2. Definir variables de entorno y diferenciar el uso de CMD frente a ENTRYPOINT.

### Variables de entorno (en el Dockerfile)

```dockerfile
ENV SPRING_DATASOURCE_URL=jdbc:postgresql://db:5432/mydb
ENV SPRING_DATASOURCE_USERNAME=admin
ENV SPRING_DATASOURCE_PASSWORD=secret
```

Estas tres variables son los valores *por defecto* que la aplicación Spring Boot leerá al iniciar. En `docker‑compose.yml` pueden **sobrescribirse** fácilmente:

```yaml
environment:
  - SPRING_DATASOURCE_URL=jdbc:postgresql://db:5432/mydb   # ← puede cambiarse aquí
  - SPRING_DATASOURCE_USERNAME=admin
  - SPRING_DATASOURCE_PASSWORD=secret
```

### CMD vs ENTRYPOINT

| Característica | `ENTRYPOINT` | `CMD` |
|----------------|--------------|-------|
| **Rol**        | Define la aplicación ejecutable del contenedor; se conserva al pasar argumentos. | Proporciona argumentos *por defecto* al entrypoint (o ejecuta un comando si no hay entrypoint). |
| **Sobrescritura en `docker run` / compose** | Los argumentos añadidos tras `docker run img arg` se añaden **después** del entrypoint. | Se reemplaza completamente con `command:` en compose o `docker run --cmd`. |
| **Uso típico** | Cuando quieres que el contenedor se comporte como un ejecutable (“real” comando). | Cuando quieres que el usuario pueda cambiar fácilmente el comando de arranque. |

**Ejemplo en nuestro Dockerfile:**

```dockerfile
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
# Si en compose hacés `command: ["java", "-Dspring.profiles.active=prod", "-jar", "/app/app.jar"]`,
# la JVM se ejecutará con esos argumentos adicionales.
```

Si prefieres usar solo `CMD`:

```dockerfile
CMD ["java", "-jar", "/app/app.jar"]
# En docker‑compose podrías después escribir `command: ["java", "-Dspring.profiles.active=prod", "-jar", "/app/app.jar"]`
# y el CMD se sobrescribiría por completo.
```

---

## 3. Componer con docker-compose.yml al menos dos servicios (aplicación y base de datos), con red de servicio y volúmenes para la persistencia.

**docker‑compose.yml (incluido):**

```yaml
version: "3.8"

services:
  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      - SPRING_DATASOURCE_URL=jdbc:postgresql://db:5432/mydb
      - SPRING_DATASOURCE_USERNAME=admin
      - SPRING_DATASOURCE_PASSWORD=secret
    depends_on:
      - db
    networks:
      - app-network

  db:
    image: postgres:15
    volumes:
      - postgres_data:/var/lib/postgresql/data
    environment:
      - POSTGRES_DB=mydb
      - POSTGRES_USER=admin
      - POSTGRES_PASSWORD=secret
    networks:
      - app-network

networks:
  app-network:
    driver: bridge

volumes:
  postgres_data:
```

**Puntos clave**

- **Dos servicios**: `app` (tu aplicación Spring) y `db` (PostgreSQL 15).
- **Red `app-network`**: driver `bridge`; permite la comunicación por nombres de servicio (el `app` alcanza al `db` usando `jdbc:postgresql://db:5432/...`).
- **Volumen `postgres_data`**: persiste los datos de la base de datos aunque los contenedores sean levantados o bajados con `docker compose down`.

---

## 4. Publicar puertos, revisar logs y ejecutar comandos dentro del contenedor.

### Publicar puertos

```yaml
ports:
  - "8080:8080"
```
- `8080` del contenedor → `8080` del host. Accede a la app en `http://localhost:8080`.

### Revisar logs

```bash
# Ver logs en tiempo real del servicio app
docker compose logs -f app

# Ver logs del servicio db
docker compose logs -f db
```

También puedes redirigirlos a un archivo:

```bash
docker compose logs app > app.log 2>&1
```

### Ejecutar comandos dentro del contenedor

```bash
# Abrir un shell bash dentro del container app
docker compose exec app bash

# Ejemplo de comandos dentro:
#   tail -f /var/log/spring/*.log
#   curl http://localhost:8080/actuator/health

# Abrir shell dentro del container db (usuario root de PostgreSQL)
docker compose exec db bash

# Conectar a la base de datos con psql:
#   psql -U admin -d mydb -h localhost
```

---

## 5. Medir y reportar el tamaño de la imagen antes y después de la optimización multi-stage.

### Después de levantar los servicios

```bash
docker compose up --build -d   # si aún no está hecho
```

### Listar imágenes y sus tamaños

```bash
docker images
```

**Muestra esperada:**

```
REPOSITORY            TAG       SIZE
myrepo/app            latest    152MB   <-- imagen optimizada (multi-stage)
postgres              15        300MB   <-- imagen oficial de PostgreSQL
```

### Tamaño solo de la imagen de la aplicación

```bash
docker image inspect --format='{{.Size}}' $(docker images -q app)
```

### Comparación "before vs after"

| Etapa | Tamaño aproximado |
|-------|-------------------|
| **Single‑stage** (JDK + Maven + fuentes) | 600 MB – 1 GB |
| **Multi‑stage** (solo JRE runtime) | ~150 MB (o menos) |

**Sugerencia de informe:** captura la salida de `docker images` antes de optimizar (si construyes una imagen sin multi‑stage) y después; incluye esas dos líneas en el PDF.

---

## 6. Entregable y cómo generar el informe en PDF

1. **Archivos obligatorios en el repositorio**
   - `Dockerfile`
   - `docker-compose.yml`
   - `README.md` (ya traducido a español)
   - `ACTIVIDADES.md` (este archivo)

2. **Informe de laboratorio (PDF)**
   - Redacta un documento `lab-report.md` siguiendo la estructura que aparece a continuación (o la que tu profesor indique).
   - Convierte a PDF con `pandoc` o cualquier editor que exporte a PDF.

**Estructura sugerida de `lab-report.md`:**

```markdown
# Informe de Laboratorio – APE9

## 1. Objetivo
(Descripción breve)

## 2. Dockerfile multi-stage
(Explica la separación de etapas y el impacto en el tamaño)

## 3. Variables de entorno y CMD vs ENTRYPOINT
(Define cada variable y la diferencia)

## 4. docker-compose.yml
(Describe los dos servicios, la red y los volúmenes)

## 5. Publicar puertos, logs y ejecución dentro del contenedor
(Incluye los comandos usados y algún output capturado)

## 6. Medición de tamaño de imagen
```
# Output de: docker images
REPOSITORY   TAG   SIZE
...
```
(Comenta el antes/después)

## 7. Contenedores vs. VMs
(Cuadro comparativo resumido)

## 8. Conclusiones y aprendizaje
```

3. **Conversión a PDF**

```bash
pandoc lab-report.md -o lab-report.pdf
```

4. **Commit final**

```bash
git add Dockerfile docker-compose.yml README.md ACTIVIDADES.md lab-report.pdf
git commit -m "Entregable APE9: multi-stage Docker, docker-compose, informe"
git push   # si el repo está en GitHub/GitLab
```

---

### Comandos rápidos para tener todo listo

```bash
# 1. Situarse en el directorio
cd /home/tayronfmv/Documentos/nube/APE9

# 2. Construir y levantar
docker compose up --build -d

# 3. Tamaño de la imagen
docker images

# 4. Logs de la app
docker compose logs -f app > app.log 2>&1

# 5. Ejecutar un comando dentro del container
docker compose exec app bash   # dentro escribe: java -version

# 6. Redactar lab-report.md (usando la plantilla de arriba)
# 7. Convertir a PDF
pandoc lab-report.md -o lab-report.pdf

# 8. Commit
git add .
git commit -m "Entregable APE9"
git push
```

Con estos pasos y archivos tienes cubierto el 100 % de las actividades pedidas y listas para entregar el informe en PDF. Si necesitas algún ajuste (cambiar puertos, añadir otro servicio, etc.) avísame y lo modificamos al instante.