# ---------------------------------------------------------
# Multi-stage Dockerfile for a Spring Boot application
# ---------------------------------------------------------
# Stage 1: Build the application using Maven + JDK
# ---------------------------------------------------------
FROM maven:3.9.6-eclipse-temurin-21 AS builder

# Set working directory
WORKDIR /app

# Copy Maven project files
COPY pom.xml .
COPY src ./src

# Run Maven build (skip tests for faster build; add -DskipTests if needed)
RUN mvn -B package -dSkipTests

# ---------------------------------------------------------
# Stage 2: Create a minimal runtime image
# ---------------------------------------------------------
FROM eclipse-temurin:21-jre-jammy

# Set working directory
WORKDIR /app

# Copy the built JAR from the builder stage
COPY --from=builder /app/target/spring-boot-postgresql-jpa-hibernate-rest-api-demo-0.0.1-SNAPSHOT.jar app.jar

# Expose the port the application runs on
EXPOSE 8080

# ---------------------------------------------------------
# Environment variables (can be overridden at runtime via docker run / compose)
# ---------------------------------------------------------
# Example Spring datasource settings (will be overridden in docker-compose)
ENV SPRING_DATASOURCE_URL=jdbc:postgresql://db:5432/mydb
ENV SPRING_DATASOURCE_USERNAME=admin
ENV SPRING_DATASOURCE_PASSWORD=secret

# ---------------------------------------------------------
# ENTRYPOINT vs CMD
# ---------------------------------------------------------
# ENTRYPOINT is used to configure the container as an executable.
# Here we use ENTRYPOINT so that the jar can be passed arguments if needed.
# CMD provides default arguments for the entrypoint; in docker-compose you
# can override cmd without changing the entrypoint.
ENTRYPOINT ["java", "-jar", "/app/app.jar"]

# If you prefer to use CMD instead, you would write:
# CMD ["java", "-jar", "/app/app.jar"]
# and then in docker-compose override with command: ...