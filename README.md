# Ape-9-Nube
# APE9 – Ejemplo multicapa con Docker y Docker‑Compose (en español)

## Objetivo
Empaquetar una aplicación multicapa en contenedores mediante Dockerfile multi-stage y orquestar sus servicios con Docker Compose, contrastando contenedores frente a máquinas virtuales.

## Actividades

1. **Escribir un Dockerfile multi-stage** que separe la etapa de compilación de la de ejecución y reduzca el tamaño de la imagen final.
2. **Definir variables de entorno** y diferenciar el uso de `CMD` frente a `ENTRYPOINT`.
3. **Componer con docker-compose.yml** al menos dos servicios (aplicación y base de datos), con red de servicio y volúmenes para la persistencia.
4. **Publicar puertos, revisar logs y ejecutar comandos** dentro del contenedor.
5. **Medir y reportar el tamaño de la imagen** antes y después de la optimización multi-stage.
6. **Entregable**: Repositorio Git con el Dockerfile, el docker-compose.yml y un README.md reproducible, más el informe de laboratorio en PDF. Calificación sobre 10 puntos.

---

## 1. Estructura del repositorio

```
APE9/
├─ Dockerfile
├─ docker-compose.yml
├─ README.md          ← este archivo
├─ spring-boot-postgresql-jpa-hibernate-rest-api-demo-master/ (código fuente)
└─ .git/ (inicializado)
```

---

## 2. Dockerfile multi-stage

```dockerfile
# ---------------------------------------------------------
# Dockerfile multi-stage para una aplicación Spring Boot
# ---------------------------------------------------------
# Etapa 1: Compilación con Maven y JDK 21
# ---------------------------------------------------------
FROM maven:3.9.6-eclipse-temurin-21 AS builder

WORKDIR /app
COPY pom.xml .
COPY src ./src

# Builda el proyecto (se omite la ejecución de pruebas para acelerar; usa -DskipTests si quieres ejecutarlas)
RUN mvn -B package -dSkipTests

# ---------------------------------------------------------
# Etapa 2: Imagen de runtime mínima (solo JRE)
# ---------------------------------------------------------
FROM eclipse-temurin:21-jre-jammy

WORKDIR /app

# Copia el JAR generado en la etapa builder
COPY --from=builder /app/target/spring-boot-postgresql-jpa-hibernate-rest-api-demo-0.0.1-SNAPSHOT.jar app.jar

# Exposición del puerto en el que escucha la aplicación
EXPOSE 8080

# ---------------------------------------------------------
# Variables de entorno (pueden sobrescribirse en docker‑compose)
# ---------------------------------------------------------
# Estas variables son los valores por defecto; en docker‑compose se reemplazarán
ENV SPRING_DATASOURCE_URL=jdbc:postgresql://db:5432/mydb
ENV SPRING_DATASOURCE_USERNAME=admin
ENV SPRING_DATASOURCE_PASSWORD=secret

# ---------------------------------------------------------
# ENTRYPOINT vs CMD
# ---------------------------------------------------------
# ENTRYPOINT hace que el contenedor se comporte como un ejecutable.
# Aquí se usa ENTRYPOINT para que el JAR sea la entrada principal.
# CMD provee argumentos por defecto para el entrypoint; en docker‑compose
# puedes sobrescribir `command:` sin modificar el entrypoint.

ENTRYPOINT ["java", "-jar", "/app/app.jar"]

# Si prefieres usar CMD en lugar de ENTRYPOINT, escribe:
#   CMD ["java", "-jar", "/app/app.jar"]
# y luego sobrescribiría con `command:` en docker‑compose.
```

**¿Qué logrará esto?**
- La primera etapa (`builder`) trae Maven y el JDK completo, compilando el proyecto.
- La segunda etapa parte de una imagen `jre` (solo runtime, sin herramientas de compilación), lo que reduce drásticamente el tamaño final (de ~600 MB‑1 GB a ~150 MB o menos).
- `ENTRYPOINT` + `CMD` queden claros: `ENTRYPOINT` fija la ejecución del JAR, `CMD` puede sobreescribirse desde la composición.

---

## 3. docker‑compose.yml

```yaml
version: "3.8"

services:
  app:
    build: .
    # Publica el puerto 8080 del contenedor en el 8080 del host
    ports:
      - "8080:8080"
    # Variables de entorno que sobrescriben las del Dockerfile
    environment:
      - SPRING_DATASOURCE_URL=jdbc:postgresql://db:5432/mydb
      - SPRING_DATASOURCE_USERNAME=admin
      - SPRING_DATASOURCE_PASSWORD=secret
    # El servicio de la app depende de que la base de datos esté lista
    depends_on:
      - db
    # Únete a la red interna para que el app pueda alcanzar al db por nombre
    networks:
      - app-network

  db:
    # Usa la imagen oficial de PostgreSQL 15
    image: postgres:15
    # Persistencia de los datos de la base de datos entre reinicios
    volumes:
      - postgres_data:/var/lib/postgresql/data
    # Configuración inicial de la base de datos
    environment:
      - POSTGRES_DB=mydb
      - POSTGRES_USER=admin
      - POSTGRES_PASSWORD=secret
    # Misma red interna
    networks:
      - app-network

# Red bridge que permite el name‑based service discovery (app ↔ db)
networks:
  app-network:
    driver: bridge

# Volumen nombrado para persistir los datos de PostgreSQL
volumes:
  postgres_data:
```

**Puntos clave**
- **Dos servicios**: `app` (tu aplicación) y `db` (PostgreSQL).
- **Red `app-network`**: enables service discovery; `app` se conecta a `db` usando el nombre de servicio.
- **Volumen `postgres_data`**: persiste los datos de la base de datos aunque los contenedores sean eliminados.

---

## 4. Levantar y usar los contenedores

### 4.1 Build y start (modo detach)

```bash
cd /ruta/a/APE9
docker compose up --build -d
```

- `–build` fuerza reconstruir las imágenes.
- `-d` ejecuta en segundo plano.

### 4.2 Acceder a la aplicación

- La aplicación estará en `http://localhost:8080`.
- Prueba con `curl http://localhost:8080/actuator/health` (si tienes Actuator habilitado).

### 4.3 Ver logs

```bash
# Logs en tiempo real del contenedor app
docker compose logs -f app

# Logs del contenedor db
docker compose logs -f db
```

### 4.4 Ejecutar comandos dentro de un contenedor

```bash
# Abrir un shell bash dentro del container app
docker compose exec app bash

# Dentro del container app puedes, por ejemplo:
#   tail -f /var/log/spring/*.log
#   curl http://localhost:8080/actuator/health

# Abrir shell dentro del container db (corre como usuario root de PostgreSQL)
docker compose exec db bash

# Usar psql para conectar a la base de datos:
#   psql -U admin -d mydb -h localhost
```

### 4.5 Detener y limpiar

```bash
# Detener y quitar containers, pero mantener el volumen de datos
docker compose down
```

Si quieres eliminar también el volumen (perderías los datos):

```bash
docker compose down -v
```

---

## 5. Medir y reportar el tamaño de la imagen

### 5.1 Después de haber ejecutado `docker compose up --build -d`

```bash
# Listar imágenes y sus tamaños
docker images
```

Deberías ver algo como:

```
REPOSITORY            TAG       SIZE
myrepo/app            latest    152MB   <-- imagen optimizada (multi-stage)
postgres              15        300MB   <-- imagen oficial de PostgreSQL
```

### 5.2 Tamaño solo de la imagen de la aplicación

```bash
docker image inspect --format='{{.Size}}' $(docker images -q app)
```

### 5.3 Comparación con una build "single‑stage" (sin optimización)

- **Single‑stage**: la imagen contendría tanto el JDK como Maven y los fuentes, típicamente entre **600 MB y 1 GB**.
- **Multi‑stage**: al usar `eclipse-temurin:21-jre-jammy` como segunda etapa, el resultado suele quedar en **150 MB o menos** (aproximadamente 75 %‑85 % de reducción).

**Sugerencia de informe**: captura la salida de `docker images` antes y después de la optimización y márquala en el informe PDF.

---

## 6. Contenedores vs. Máquinas Virtuales (cuadro comparativo)

| Aspecto               | Contenedor                              | Máquina Virtual (VM)                     |
|-----------------------|-----------------------------------------|----------------------------------------|
| **Kernel**            | Compartido con el sistema host          | Kernel invitado aislado                |
| **Tiempo de arranque**| Segundos (o milisegundos)               | Minutos                                 |
| **Overhead de recursos** | Casi nulo (solo la capa necesaria)   | Full OS (puede incluir GUI o headless) |
| **Portabilidad**      | Imagen Docker en cualquier entorno      | Imagen de hipervisor (VMware, Hyper‑V) |
| **Aislamiento**       | Aislamiento a nivel de proceso          | Aislamiento a nivel de hardware        |
| **Superficie de ataque** | Menor (solo lo necesario)            | Mayor (todo el sistema operativo)      |
| **Caso de uso típico**| Microservicios, escalado rápido        | Aplicaciones monolíticas, legado, aislamiento fuerte |

*En la práctica, los contenedores se prefieren para arquitecturas nube‑native y micro‑servicios por su ligereza y rapidez de arranque; las VMs siguen siendo útiles cuando se necesita aislamiento de SO completo o ejecutar sistemas operativos sin modificar.*

---

## 7. Generar el informe de laboratorio en PDF

El informe debe cubrir los puntos 1‑5 de las actividades. Una forma sencilla es:

1. **Crear un archivo Markdown** (ej. `lab-report.md`) con la estructura siguiente:

```markdown
# Informe de Laboratorio – APE9

## 1. Objetivo
(Descripción breve)

## 2. Dockerfile multi-stage
(Explica la separación de etapas y el impacto en el tamaño)

## 3. Variables de entorno y CMD vs ENTRYPOINT
(Define cada variable y la diferencia entre CMD y ENTRYPOINT)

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

2. **Convertir a PDF** (requiere `pandoc` o cualquier editor que exporte a PDF):

```bash
pandoc lab-report.md -o lab-report.pdf
```

3. **Incluir el PDF** en el repositorio Git y asegurar que los tres archivos fundamentales (`Dockerfile`, `docker-compose.yml`, `README.md`) también estén commitados.

---

##  Próximos pasos inmediatos

```bash
# 1. Inicializar/revisar el repo (ya hecho)
cd /home/tayronfmv/Documentos/nube/APE9
git status

# 2. Construir y levantar los servicios
docker compose up --build -d

# 3. Anotar el tamaño de la imagen
docker images

# 4. Capturar logs y ejecutar un comando de prueba
docker compose logs -f app > app.log 2>&1
docker compose exec app bash -c "java -version"

# 5. Redactar lab-report.md (usando la plantilla de arriba)
# 6. Convertir a PDF: pandoc lab-report.md -o lab-report.pdf
# 7. Commit todos los archivos (incluye el PDF) al repositorio.
```

---

¡Con estos archivos y comandos tienes cubierto el entregable! Si necesitas ajustar nombres, puertos o añadir más servicios, solo dímelo y lo modificamos al instante.
