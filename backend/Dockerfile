# --- Stage 1: Build ---
FROM maven:3.9-eclipse-temurin-17-alpine AS builder

WORKDIR /app

# Copy pom.xml first to resolve and cache dependencies
COPY pom.xml .
RUN mvn dependency:go-offline -B

# Copy sources and package
COPY src ./src
RUN mvn package -DskipTests -B

# --- Stage 2: Run ---
FROM eclipse-temurin:17-jre-alpine

WORKDIR /app

# Copy the built jar from the builder stage
COPY --from=builder /app/target/backend-*.jar app.jar

# Expose port (default Spring Boot port)
EXPOSE 8080

# Environment defaults (can be overridden at runtime)
ENV SERVER_PORT=8080

# Run the jar
ENTRYPOINT ["java", "-jar", "app.jar"]
