# Ecosistema Proyecto Final - Dockerización

Este repositorio contiene la configuración para ejecutar todo el ecosistema del proyecto en contenedores de Docker utilizando **Docker Compose**. El proyecto consta de los siguientes servicios:

1. **Frontend**: Aplicación en React + TypeScript y Vite, compilada y servida con Nginx en el puerto `8081`.
2. **Backend**: API REST en Java Spring Boot (Java 17) que corre en el puerto `8080` y se conecta a Redis y PostgreSQL.
3. **Arduino Flask App**: Servidor en Python Flask que se conecta a una cámara para el procesamiento de imágenes con Roboflow y (opcionalmente) envía datos a una pantalla LCD mediante puerto serial (corriendo en el puerto `3000`).
4. **Redis**: Contenedor de base de datos en memoria para la caché del backend (puerto `6379`).
5. **Base de Datos (Opcional)**: Contenedor PostgreSQL local.

---

## Requisitos Previos

- Tener instalado [Docker Desktop](https://www.docker.com/products/docker-desktop/) (asegúrate de que el motor de Docker esté iniciado antes de ejecutar los comandos).
- Tener un archivo `.env` configurado en la raíz del proyecto (ya se ha generado uno por defecto a partir del `.env.example`).

---

## Estructura del Archivo `.env`

Las variables de entorno principales están unificadas en el archivo `.env` de la raíz del proyecto:

*   `ROBOFLOW_API_KEY`: Tu API Key para la detección de Roboflow.
*   `ROBOFLOW_MODEL_ID`: El identificador de modelo de Roboflow para clasificar basura.
*   `DATABASE_URL`: La URL JDBC de la base de datos (por defecto apunta a la base de datos externa remota).
*   `REDIS_HOST`: Establecido como `redis` para la comunicación interna entre contenedores.
*   `BACKEND_URL`: URL interna del backend que usa la Flask App (`http://backend:8080/api/puntos/registrar-reciclaje`).
*   `VITE_API_URL`: URL del backend resuelta por el navegador del usuario (`http://localhost:8080/api`).

---

## Inicio Rápido (Docker Compose)

Para construir y levantar todos los servicios en segundo plano:

```bash
docker compose up -d --build
```

Para verificar que todos los contenedores estén corriendo de forma correcta:

```bash
docker compose ps
```

Para ver los logs en tiempo real de todos los servicios:

```bash
docker compose logs -f
```

---

## Acceso a las Aplicaciones

Una vez levantado el ecosistema, puedes acceder a:

*   **Frontend (Panel de usuario)**: [http://localhost:8081](http://localhost:8081)
*   **Backend API (Swagger Docs)**: [http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html)
*   **Arduino Flask App (Panel de captura)**: [https://localhost:3000](https://localhost:3000) (Nota: usa HTTPS. Si el navegador advierte del certificado autofirmado, haz clic en "Aceptar riesgo y continuar").

---

## Consideraciones Especiales

### 1. Conexión a Base de Datos (Local vs. Remota)
Por defecto, el backend Dockerizado se conecta a la base de datos externa configurada en `.env` (`jdbc:postgresql://72.61.132.80:5430/postgres`).

Si deseas utilizar una base de datos **PostgreSQL local** levantada en Docker:
1. Abre el archivo `docker-compose.yml` y descomenta la sección del servicio `db` y el volumen `postgres_data`.
2. También descomenta la dependencia `- db` dentro del servicio `backend`.
3. Edita tu archivo `.env` en la raíz del proyecto para actualizar las siguientes variables:
   ```ini
   DATABASE_URL=jdbc:postgresql://db:5432/postgres
   DATABASE_USER=postgres
   DATABASE_PASSWORD=postgres_dev_password
   ```

### 2. Puerto Serial / Comunicación Arduino
El contenedor de Python Flask (`arduino-app`) utiliza el puerto serial (`COM7` por defecto) para enviar información a la pantalla LCD física del Arduino.
*   **Restricción de Windows/macOS**: Docker Desktop en Windows y macOS no admite el mapeo nativo directo de dispositivos seriales COM al contenedor a través de `--device`.
*   **Comportamiento Seguro**: El código ha sido modificado para que, si el puerto COM no está disponible, el programa registre una advertencia y **siga funcionando normalmente**. No se detendrá ni arrojará un error fatal al recibir capturas o enviar datos.
*   **Ejecución en Linux**: Si usas Linux y el Arduino está en `/dev/ttyACM0`, puedes descomentar y mapear el dispositivo en `docker-compose.yml` en la sección del servicio `arduino-app`:
    ```yaml
    devices:
      - "/dev/ttyACM0:/dev/ttyACM0"
    ```
    Y actualizar en tu `.env`:
    ```ini
    SERIAL_PORT=/dev/ttyACM0
    ```
