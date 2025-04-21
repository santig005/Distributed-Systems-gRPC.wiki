# Configuración e Instalación Detallada

Esta guía expande las instrucciones del README para configurar y ejecutar el proyecto.

## Requisitos Previos

*   **Docker & Docker Compose:** Esencial para la ejecución recomendada. [Instalar Docker](https://www.docker.com/get-started).
*   **(Opcional) Entornos Nativos:**
    *   Java JDK 17 o superior.
    *   Maven 3.8+.
    *   Go (última versión estable).
    *   Node.js (versión LTS recomendada).
    *   Cliente `protoc` y plugins gRPC correspondientes para [Java](https://grpc.io/docs/languages/java/quickstart/), [Go](https://grpc.io/docs/languages/go/quickstart/), [Node.js](https://grpc.io/docs/languages/node/quickstart/).

## Configuración

### Variables de Entorno

Los servicios Node.js (`order_service`, `product_service`) utilizan archivos `.env` para configuración. Asegúrate de que existan y contengan los valores correctos, especialmente las URLs de los otros servicios y de RabbitMQ.

*   **`order_service/.env`:**
    ```dotenv
    ORDER_PROTO_PATH=../../libs/protobufs/order.proto
    PRODUCT_PROTO_PATH=../../libs/protobufs/product.proto
    USER_PROTO_PATH=../../libs/protobufs/users.proto
    # URLs internas de Docker Compose (nombres de servicio)
    PRODUCT_SERVICE_URL=product-service:50053
    USER_SERVICE_URL=user-service:50051
    RABBITMQ_URL=amqp://guest:guest@rabbitmq:5672 # 'rabbitmq' es el nombre del servicio en docker-compose
    ORDER_SERVICE_HOST=0.0.0.0
    ORDER_SERVICE_PORT=50054
    # Logging
    LOG_LEVEL=info
    LOG_FILE=./logs/order_service.log
    ```
*   **`product_service/.env`:** (Asegúrate de crearlo si no existe)
    ```dotenv
    PRODUCT_PROTO_PATH=../../libs/protobufs/product.proto
    PRODUCT_SERVICE_HOST=0.0.0.0
    PRODUCT_SERVICE_PORT=50053
    # Otras URLs si este servicio llamara a otros
    ```
*   **`api-gateway/src/main/resources/application.yml`:** Contiene la configuración de Spring, incluyendo las URLs de los servicios gRPC y RabbitMQ. Asegúrate que los hosts coincidan con los nombres de servicio de Docker Compose o las IPs/DNS correspondientes.
    ```yaml
    server:
      port: 8080 # Puerto del Gateway

    spring:
      application:
        name: api-gateway
      # Configuración RabbitMQ (ejemplo)
      rabbitmq:
        host: rabbitmq # Nombre del servicio Docker
        port: 5672
        username: guest
        password: guest
      # Configuración Cloud Gateway (rutas ahora en GatewayRouteConfig.java)

    # Configuración específica de los clientes gRPC
    services:
      user:
        host: user-service # Nombre del servicio Docker
        port: 50051       # Puerto gRPC del User Service (Go)
      product:
        host: product-service
        port: 50053
      order:
        host: order-service
        port: 50054

    # ... otras configuraciones de Spring ...
    ```
*   **`user_service` (Go):** La configuración (URLs de otros servicios, si los llamara) generalmente se maneja mediante flags, variables de entorno leídas en `main.go`, o archivos de configuración. Revisa `main.go` para ver cómo se determinan los puertos y otras configuraciones.

### Puertos

Asegúrate de que los puertos definidos en `docker-compose.yml` y en las configuraciones de los servicios no entren en conflicto con otros servicios corriendo en tu máquina local. Los puertos expuestos por `docker-compose.yml` son los que usarás para acceder desde tu navegador o `curl`. Los puertos internos son para la comunicación entre contenedores.

## Ejecución con Docker Compose (Recomendado)

1.  Navega a la raíz del proyecto.
2.  Ejecuta: `docker-compose -f deployments/docker-compose.yml up --build`
3.  Espera a que todos los servicios inicien. Busca mensajes como "escuchando en...", "Started ApiGatewayApplication...", "Connected to RabbitMQ...", etc.
4.  Accede al API Gateway (usualmente `http://localhost:8080`) y a la UI de RabbitMQ (`http://localhost:15672`).

## Ejecución Manual (Desarrollo/Debug)

Si necesitas ejecutar un servicio individualmente:

*   **API Gateway (Java):**
    1.  Navega a `api-gateway/`.
    2.  (Si es la primera vez o cambiaste protos) Regenera fuentes gRPC: `mvn clean generate-sources`
    3.  Ejecuta: `mvn spring-boot:run` (Asegúrate que los otros servicios y RabbitMQ estén accesibles en las URLs configuradas en `application.yml`).
*   **Order Service (Node.js):**
    1.  Navega a `microservices/order_service/`.
    2.  Instala dependencias: `npm install`
    3.  Inicia el servicio: `npm start` (o `node server.js`). Asegúrate que el `.env` apunte a las URLs correctas (podrían ser `localhost` si los otros servicios corren localmente).
*   **Product Service (Node.js):**
    1.  Navega a `microservices/product_service/`.
    2.  Instala dependencias: `npm install`
    3.  Inicia el servicio: `npm start` (o `node server.js`).
*   **User Service (Go):**
    1.  Navega a `microservices/user_service/`.
    2.  (Si es la primera vez o cambiaste protos) Regenera fuentes gRPC: `protoc --go_out=. --go-grpc_out=. ../../libs/protobufs/users.proto` (Ajusta la ruta al proto si es necesario).
    3.  Descarga dependencias: `go mod tidy`
    4.  Ejecuta: `go run main.go`
*   **RabbitMQ:** Necesitarás una instancia corriendo separadamente (puede ser un contenedor Docker: `docker run -d --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:3-management`).

**Importante:** Al ejecutar manualmente, la configuración de red (URLs en `.env`, `application.yml`) es crucial y debe apuntar a donde los otros servicios estén *realmente* escuchando (ej: `localhost:<port>` o IPs específicas).