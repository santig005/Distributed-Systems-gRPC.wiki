This is the actual structure of my project, now when a microservices is already again on, i need to send the request stored in the queue in rabbitMQ (im alredy queuing the requests for each microservice, so when a microservice is not available or doesn't answer then the api-gateway send the request to the respective queue), give me the step by step, in which files i have to create a new logic or create new ones for this. I need also general recommendations regarding clean code, for example in order I need the order to reduce the money spent in the order from the user's balance, this is very important, in the server.js of that file by default it is requested a user and a product but that's not necesary, maybe you can learn from there to modify the balance, also, if you see, to request an order there is a mistake and is that it is needed a total, which is useless because actually it is meant to be calculated by order, not sent by api-gateway, so you have to modify that too, as well as the .proto of order

├── .gitignores
├── .vscode
│   └── settings.json
├── README.md
├── api-gateway
│   ├── .gitattributes
│   ├── .gitignore
│   ├── .mvn
│   │   └── wrapper
│   │       └── maven-wrapper.properties
│   ├── mvnw
│   ├── mvnw.cmd
│   ├── pom.xml
│   └── src
│       ├── main
│       │   ├── java
│       │   │   ├── com
│       │   │   │   └── eafit
│       │   │   │       └── api_gateway
│       │   │   │           ├── ApiGatewayApplication.java
│       │   │   │           ├── config
│       │   │   │           │   └── GatewayConfig.java
│       │   │   │           ├── grpc
│       │   │   │           │   ├── OrderServiceClient.java
│       │   │   │           │   ├── ProductServiceClient.java
│       │   │   │           │   └── UserServiceClient.java
│       │   │   │           └── mom
│       │   │   │               └── RabbitMQService.java
│       │   │   ├── order
│       │   │   │   ├── Order.java
│       │   │   │   └── OrderServiceGrpc.java
│       │   │   ├── product
│       │   │   │   ├── Product.java
│       │   │   │   └── ProductServiceGrpc.java
│       │   │   ├── user
│       │   │   │   ├── GetUserResponse.java
│       │   │   │   ├── GetUserResponseOrBuilder.java
│       │   │   │   ├── GetUsersRequest.java
│       │   │   │   ├── GetUsersRequestOrBuilder.java
│       │   │   │   ├── User.java
│       │   │   │   ├── UserOrBuilder.java
│       │   │   │   ├── UserOuterClass.java
│       │   │   │   └── UserServiceGrpc.java
│       │   │   └── usuario
│       │   │       ├── UserServiceGrpc.java
│       │   │       └── Users.java
│       │   └── resources
│       │       ├── application.properties
│       │       └── application.yml
│       └── test
│           └── java
│               └── com
│                   └── eafit
│                       └── api_gateway
│                           └── ApiGatewayApplicationTests.java
├── client
│   └── This.js
├── deployments
│   └── docker-compose.yml
├── libs
│   └── protobufs
│       ├── order.proto
│       ├── product.proto
│       └── users.proto
├── microservices
│   ├── order_service
│   │   ├── .env
│   │   ├── orders.js
│   │   ├── orders.json
│   │   ├── package-lock.json
│   │   ├── package.json
│   │   └── server.js
│   ├── product_service
│   │   ├── .env
│   │   ├── package-lock.json
│   │   ├── package.json
│   │   └── server.js
│   └── user_service
│       ├── genproto
│       │   └── users
│       │       ├── users.pb.go
│       │       └── users_grpc.pb.go
│       ├── go.mod
│       ├── go.sum
│       ├── grpc
│       │   └── grpc.go
│       ├── handler
│       │   └── user
│       │       ├── grpc.go
│       │       └── http.go
│       ├── main.go
│       ├── server
│       │   └── http.go
│       ├── service
│       │   └── user.go
│       ├── types
│       │   └── types.go
│       ├── users.json
│       └── utils
│           └── util.go
├── mom
│   └── This.java
└── tests
    └── This.py

This is GatewayConfig.java

package com.eafit.api_gateway.config;

import com.eafit.api_gateway.mom.RabbitMQService;
import org.springframework.amqp.core.Queue;
import reactor.core.publisher.Mono;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.cloud.gateway.route.RouteLocator;
import org.springframework.cloud.gateway.route.builder.RouteLocatorBuilder;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpStatus;

import com.eafit.api_gateway.grpc.UserServiceClient;
import com.eafit.api_gateway.grpc.ProductServiceClient;
import com.eafit.api_gateway.grpc.OrderServiceClient;
import order.Order.OrderResponse;
import product.Product.ProductResponse;
import usuario.Users.GetUserResponse;
import com.google.protobuf.util.JsonFormat;

import org.springframework.core.io.buffer.DataBufferUtils;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.core.type.TypeReference;
import java.nio.charset.StandardCharsets;
import java.util.List;

@Configuration
public class GatewayConfig {

    @Autowired
    private UserServiceClient userServiceClient;
    @Autowired
    private ProductServiceClient productServiceClient;
    @Autowired
    private OrderServiceClient orderServiceClient;
    @Autowired
    private RabbitMQService rabbitMQService;

    private String errorJson = """
                        {
                        "status": "accepted",
                        "message": "El microservicio no está disponible en este momento. La solicitud ha sido encolada para su procesamiento."
                        }
                        """;

    @Bean
    public RouteLocator customRouteLocator(RouteLocatorBuilder builder) {
                return builder.routes()
                .route("user-service", r -> r.path("/api/users/**").and().method("GET")
                        .filters(f -> f.filter((exchange, chain) -> {
                            try {
                                String userId = exchange.getRequest().getPath().toString().split("/")[3]; // Obtiene el ID del usuario de la ruta 
                                System.out.println("ID de usuario: " + userId);

                                
                                if(userId == null) {
                                    exchange.getResponse().setStatusCode(HttpStatus.BAD_REQUEST);
                                    return exchange.getResponse().setComplete();
                                }
                                GetUserResponse response = userServiceClient.getUser(userId);
                                System.out.println("📦 gRPC user response proto object:");
                System.out.println(response.toString());

                String responseJson = JsonFormat.printer().print(response);
                System.out.println("🔸 Response JSON a enviar al cliente:");
                System.out.println(responseJson);
                // ————————————————————————————————
                                
                                exchange.getResponse().setStatusCode(HttpStatus.OK);
                                exchange.getResponse().getHeaders().add("Content-Type", "application/json");
                                return exchange.getResponse().writeWith(
                                    Mono.just(exchange.getResponse().bufferFactory().wrap(responseJson.getBytes()))
                                );
                            } catch (Exception e) {
                                String requestBody = exchange.getRequest().getPath().toString();
                                rabbitMQService.sendToQueue("user-service-queue",requestBody);
                                System.out.println("se se envió a la cola de RabbitMQ: ");
                                
                                exchange.getResponse().setStatusCode(HttpStatus.ACCEPTED);
                                exchange.getResponse().getHeaders().add("Content-Type", "application/json");
                                return exchange.getResponse().writeWith(
                                    Mono.just(exchange.getResponse().bufferFactory().wrap(errorJson.getBytes()))
                                );
                            }
                        }))
                        .uri("no://op"))
                        .route("product-service", r -> r.path("/api/products/**")
                        .filters(f -> f.filter((exchange, chain) -> {
                            try {//protoc --go_out=. --go-grpc_out=. libs/protobufs/users.proto
                                String productId = exchange.getRequest().getPath().toString().split("/")[3]; // Ejemplo: /api/products/1
                                System.out.println("ID de product: " + productId);
                                ProductResponse response = productServiceClient.getProduct(productId);
                               // Serializa el objeto a formato JSON
                                String responseJson = JsonFormat.printer().print(response);
                                
                                exchange.getResponse().setStatusCode(HttpStatus.OK);
                                exchange.getResponse().getHeaders().add("Content-Type", "application/json");
                                return exchange.getResponse().writeWith(
                                    Mono.just(exchange.getResponse().bufferFactory().wrap(responseJson.getBytes()))
                                );
                            } catch (Exception e) {
                                String requestBody =exchange.getRequest().getPath().toString();
                                rabbitMQService.sendToQueue("product-service-queue",requestBody);
                                System.out.println("se se envió a la cola de RabbitMQ: ");
                                
                                exchange.getResponse().setStatusCode(HttpStatus.ACCEPTED);
                                exchange.getResponse().getHeaders().add("Content-Type", "application/json");
                                return exchange.getResponse().writeWith(
                                    Mono.just(exchange.getResponse().bufferFactory().wrap(errorJson.getBytes()))
                                );
                            }
                        }))
                        .uri("no://op"))
                        .route("order-service", r -> r.path("/api/orders/**").and().method("GET")
                        .filters(f -> f.filter((exchange, chain) -> {
                            try {
                                String orderId = exchange.getRequest().getPath().toString().split("/")[3]; // Obtiene el ID del pedido de la ruta
                                System.out.println("ID de pedido: " + orderId);
                                if(orderId == null) {
                                    exchange.getResponse().setStatusCode(HttpStatus.BAD_REQUEST);
                                    return exchange.getResponse().setComplete();
                                }
                                System.out.println("Vamos a llamar al servicio de pedidos...");
                                // Aquí deberías llamar al cliente gRPC para obtener la información del pedido
                                OrderResponse response = orderServiceClient.getOrder(orderId);
                                System.out.println("Respuesta del servicio de pedidos: " + response);
                                // Serializa el objeto a formato JSON
                                String responseJson = JsonFormat.printer().print(response);
                                

                                exchange.getResponse().setStatusCode(HttpStatus.OK);
                                exchange.getResponse().getHeaders().add("Content-Type", "application/json");
                                return exchange.getResponse().writeWith(
                                    Mono.just(exchange.getResponse().bufferFactory().wrap(responseJson.getBytes()))
                                );
                            } catch (Exception e) {
                                String requestBody = exchange.getRequest().getPath().toString();
                                rabbitMQService.sendToQueue("order-service-queue",requestBody);
                                System.out.println("se se envió a la cola de RabbitMQ: ");
                                
                                exchange.getResponse().setStatusCode(HttpStatus.ACCEPTED);
                                exchange.getResponse().getHeaders().add("Content-Type", "application/json");
                                return exchange.getResponse().writeWith(
                                    Mono.just(exchange.getResponse().bufferFactory().wrap(errorJson.getBytes()))
                                );
                            }
                        }))
                        .uri("no://op"))
			.route("order-service-create", r -> r
            .path("/api/orders").and().method("POST")
            .filters(f -> f.filter((exchange, chain) -> {
                System.out.println("entramos a post");
                return DataBufferUtils.join(exchange.getRequest().getBody())
                  .flatMap(dataBuffer -> {
                    System.out.println("ya obtuvimos el cuerpo");
                      byte[] bytes = new byte[dataBuffer.readableByteCount()];
                      dataBuffer.read(bytes);
                      DataBufferUtils.release(dataBuffer);

                      try {
                        System.out.println("entramos en el try");
                          // 2) Parseamos JSON de entrada
                          ObjectMapper mapper = new ObjectMapper();
                          JsonNode json = mapper.readTree(bytes);
                          String userId = json.get("userId").asText();
                          List<String> productIds = mapper.convertValue(
                            json.get("productIds"),
                            new TypeReference<List<String>>() {}
                          );
                          float total = (float) json.get("total").asDouble();
                            System.out.println("otra vez aqui");
                                // 3) Llamada gRPC a createOrder
                                // 3) Llamada gRPC a createOrder
                var response = orderServiceClient.createOrder(userId, productIds, total);

                // ———————————  IMPRIME AQUÍ  ———————————
                System.out.println("📦 gRPC createOrder response proto object:");
                System.out.println(response.toString());

                String responseJson = JsonFormat.printer().print(response);
                System.out.println("🔸 Response JSON a enviar al cliente:");
                System.out.println(responseJson);
                // ——————————————————————————————————————————

                
                // 5) Respondemos con CREATED (201)
                exchange.getResponse().setStatusCode(HttpStatus.CREATED);
                exchange.getResponse().getHeaders().add("Content-Type", "application/json");
                return exchange.getResponse().writeWith(
                Mono.just(exchange.getResponse()
                    .bufferFactory()
                    .wrap(responseJson.getBytes()))
                ).then(Mono.fromRunnable(() -> {
                      System.out.println("Respuesta enviada exitosamente");
                  }));

                      } catch (Exception e) {
                          // Encolamos la petición original y devolvemos accepted
                          String body = new String(bytes, StandardCharsets.UTF_8);
                          rabbitMQService.sendToQueue("order-service-queue", body);

                          exchange.getResponse().setStatusCode(HttpStatus.ACCEPTED);
                          exchange.getResponse().getHeaders().add("Content-Type", "application/json");
                          return exchange.getResponse().writeWith(
                            Mono.just(exchange.getResponse()
                              .bufferFactory()
                              .wrap(errorJson.getBytes(StandardCharsets.UTF_8)))
                          );
                      }
                  });
            }))
            .uri("no://op"))
                .build();   
    } 
    

    @Bean
    public Queue orderServiceQueue() {
        return new Queue("order-service-queue", true);
    }
    @Bean
    public Queue userServiceQueue() {
        return new Queue("user-service-queue", true);
    }
    @Bean
    public Queue productServiceQueue() {
        return new Queue("product-service-queue", true);
    }
}


UserServiceClient.java:
package com.eafit.api_gateway.grpc;

import io.grpc.ManagedChannel;
import io.grpc.ManagedChannelBuilder;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Service;

// Importa las clases generadas por el compilador de proto
import usuario.UserServiceGrpc;
import usuario.Users.GetUserResponse;





import usuario.Users.GetUserRequest; // Ensure this matches the actual package and class name


import jakarta.annotation.PostConstruct;


//import jakarta.annotation.PostConstruct;

@Service
public class UserServiceClient {

    @Value("${services.user.host}")
    private String userServiceHost;

    @Value("${services.user.port}")
    private int userServicePort;
    
    // Usa el stub generado para el servicio de usuario
    private UserServiceGrpc.UserServiceBlockingStub blockingStub;

    @PostConstruct
    public void init() {
        ManagedChannel channel = ManagedChannelBuilder.forAddress(userServiceHost, userServicePort)
                .usePlaintext() // Cambiar a TLS en producción
                .build();
        blockingStub = UserServiceGrpc.newBlockingStub(channel);
    }

    // Si el método en el proto es getUser, usa ese nombre
    public GetUserResponse getUser(String userId) {
        // Crea la solicitud usando el builder del proto
        GetUserRequest request = GetUserRequest.newBuilder()
                .setUserId(Integer.parseInt(userId)) // Asegúrate de que el tipo coincida con lo que espera el servicio
                .build();
        // Realiza la llamada remota con el stub
        return blockingStub.getUser(request);
    }
}


grpc/OrderServiceClient.java:
package com.eafit.api_gateway.grpc;

import io.grpc.ManagedChannel;
import io.grpc.ManagedChannelBuilder;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Service;

import order.OrderServiceGrpc;
import order.Order.OrderRequest;
import order.Order.OrderResponse;
import order.Order.OrderByIdRequest;
import jakarta.annotation.PostConstruct;
import jakarta.annotation.PreDestroy;

import java.util.concurrent.TimeUnit;
import java.util.List;

@Service
public class OrderServiceClient {

  @Value("${services.order.host}")
  private String orderServiceHost;

  @Value("${services.order.port}")
  private int orderServicePort;

  private OrderServiceGrpc.OrderServiceBlockingStub blockingStub;

  private ManagedChannel channel;

  @PostConstruct
  public void init() {
    this.channel = ManagedChannelBuilder.forAddress(orderServiceHost, orderServicePort)
        .usePlaintext() // Use TLS in production
        .build();
    blockingStub = OrderServiceGrpc.newBlockingStub(this.channel);
  }

  public OrderResponse createOrder(String userId, List<String> productIds, float total) {
    OrderRequest request = OrderRequest.newBuilder()
        .setUserId(userId)
        .addAllProductIds(productIds)
        .setTotal(total)
        .build();
    return blockingStub.createOrder(request);
  }

  public OrderResponse getOrder(String orderId) {
    try {
      System.out.println("Order ID: " + orderId);
      OrderByIdRequest request = OrderByIdRequest.newBuilder()
        .setId(orderId)
        .build();
        System.out.println("Request: " + request.toString());
      OrderResponse o= blockingStub.getOrder(request);
      System.out.println("Response: " + o.toString());
      return o;
    } catch (Exception e) {
      System.err.println("Error while fetching order: " + e.getMessage());
      e.printStackTrace();
      return null; // Handle this appropriately in your application
    }
  }

  /* @PreDestroy
  public void shutdown() {
    if (channel!= null) {
      System.out.println("Shutting down gRPC channel...");
      try {
        channel.shutdown().awaitTermination(5, TimeUnit.SECONDS);
        System.out.println("gRPC channel shut down successfully.");
      } catch (InterruptedException e) {
        System.out.println("Error shutting down gRPC channel: " + e.getMessage());
        Thread.currentThread().interrupt(); // Restore the interrupted status
      }
    }
  } */
}

ProductServiceClient.java
  package com.eafit.api_gateway.grpc;

  import io.grpc.ManagedChannel;
  import io.grpc.ManagedChannelBuilder;

  import org.springframework.beans.factory.annotation.Value;
  import org.springframework.stereotype.Service;

  // Importa las clases generadas por el compilador de proto
  import product.ProductServiceGrpc;
  import product.Product.ProductRequest;
  import product.Product.ProductResponse;

  import jakarta.annotation.PostConstruct;

  @Service
  public class ProductServiceClient {

    @Value("${services.product.host}")
      private String productServiceHost;

      @Value("${services.product.port}")
      private int productServicePort;
      
      // Usa el stub generado para el servicio de producto
      private ProductServiceGrpc.ProductServiceBlockingStub blockingStub;

      @PostConstruct
      public void init() {
          ManagedChannel channel = ManagedChannelBuilder.forAddress(productServiceHost, productServicePort)
                  .usePlaintext() // Cambiar a TLS en producción
                  .build();
          blockingStub = ProductServiceGrpc.newBlockingStub(channel);
      }

      // Si el método en el proto es getProduct, usa ese nombre
      public ProductResponse getProduct(String productId) {
          // Crea la solicitud usando el builder del proto
          ProductRequest request = ProductRequest.newBuilder()
                  .setId(productId)
                  .build();
          // Realiza la llamada remota con el stub
          return blockingStub.getProduct(request);
      }
  }


ApiGatewayApplication
package com.eafit.api_gateway;

import org.springframework.amqp.rabbit.core.RabbitTemplate;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import jakarta.annotation.PostConstruct;
@SpringBootApplication
public class ApiGatewayApplication {
    @Autowired
    private RabbitTemplate rabbitTemplate;

    public static void main(String[] args) {
        SpringApplication.run(ApiGatewayApplication.class, args);
    }

    @PostConstruct
    public void checkConnection() {
        try {
            rabbitTemplate.execute(channel -> {
                System.out.println("Conexión a RabbitMQ establecida correctamente");
                return null;
            });
        } catch (Exception e) {
            System.err.println("Error al conectar a RabbitMQ: " + e.getMessage());
        }
    }
}

Y este es el archivo server de nuestro microservicio product
import grpc from '@grpc/grpc-js';
import protoLoader from '@grpc/proto-loader';
import path from 'path';
import { fileURLToPath } from 'url';
import dotenv from 'dotenv';

dotenv.config();

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);

const PROTO_PATH = path.join(__dirname, process.env.PROTO_PATH);
const HOST = process.env.PRODUCT_SERVICE_HOST || '0.0.0.0';
const PORT = process.env.PRODUCT_SERVICE_PORT || '50053';
const ADDRESS = `${HOST}:${PORT}`;

// Cargar el proto
const packageDefinition = protoLoader.loadSync(PROTO_PATH);
const productProto = grpc.loadPackageDefinition(packageDefinition).product;

// Base de datos simulada
const products = {
  1: {
    id: '1',
    name: 'Silla ergonómica',
    description: 'Ideal para oficina y largas jornadas de trabajo',
    price: 199,
  },
  2: {
    id: '2',
    name: 'Mesa de madera',
    description: 'Escritorio amplio y robusto para home office',
    price: 249.5,
  },
  3: {
    id: '3',
    name: 'Lámpara LED',
    description: 'Luz blanca ajustable con brazo flexible',
    price: 39.9,
  },
  4: {
    id: '4',
    name: 'Estantería modular',
    description: 'Organizador de libros y documentos de 5 niveles',
    price: 89.0,
  },
};

// Lógica del servicio
function getProduct(call, callback) {
  const product = products[call.request.id];
  if (product) {
    callback(null, product);
  } else {
    callback(new Error('Producto no encontrado'));
  }
}

// Iniciar servidor
function main() {
  const server = new grpc.Server();
  server.addService(productProto.ProductService.service, {
    GetProduct: getProduct,
  });

  server.bindAsync(ADDRESS, grpc.ServerCredentials.createInsecure(), () => {
    console.log(`🟢 ProductService escuchando en ${ADDRESS}`);
    server.start();
  });
}

main();

libs/protobuf/order.proto:
syntax = "proto3";

package order;

service OrderService {
  rpc CreateOrder (OrderRequest) returns (OrderResponse);
  rpc GetOrder (OrderByIdRequest) returns (OrderResponse);
}

message OrderRequest {
  string user_id = 1;
  repeated string product_ids = 2;
  float total = 3;
}

message OrderByIdRequest {
  string id = 1;
}

message OrderResponse {
  string id = 1;
  string user_id = 2;
  repeated string product_ids = 3;
  float total = 4;
  string status = 5;
}



microservice order:
server.js:
import grpc from '@grpc/grpc-js';
import protoLoader from '@grpc/proto-loader';
import dotenv from 'dotenv';
import path from 'path';
import { fileURLToPath } from 'url';
import { createOrder, getOrder } from './orders.js';

dotenv.config();

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);

// === Configuration ===
const ORDER_PROTO_PATH = path.join(__dirname, process.env.ORDER_PROTO_PATH);
const PRODUCT_PROTO_PATH = path.join(__dirname, process.env.PRODUCT_PROTO_PATH);
const USER_PROTO_PATH = path.join(__dirname, process.env.USER_PROTO_PATH);

const PRODUCT_SERVICE_URL = process.env.PRODUCT_SERVICE_URL;
const USER_SERVICE_URL = process.env.USER_SERVICE_URL;

const HOST = process.env.ORDER_SERVICE_HOST || '0.0.0.0';
const PORT = process.env.ORDER_SERVICE_PORT || '50054';
const ADDRESS = `${HOST}:${PORT}`;

// === Load proto definitions ===
const orderDefinition = protoLoader.loadSync(ORDER_PROTO_PATH);
const orderProto = grpc.loadPackageDefinition(orderDefinition).order;

const productDefinition = protoLoader.loadSync(PRODUCT_PROTO_PATH);
const productProto = grpc.loadPackageDefinition(productDefinition).product;

const userDefinition = protoLoader.loadSync(USER_PROTO_PATH);
const userProto = grpc.loadPackageDefinition(userDefinition).usuario;

// === Create gRPC clients ===
const productClient = new productProto.ProductService(
  PRODUCT_SERVICE_URL,
  grpc.credentials.createInsecure()
);

const userClient = new userProto.UserService(
  USER_SERVICE_URL,
  grpc.credentials.createInsecure()
);

function createOrderHandler(call, callback) {
  console.log("vamos a crear una order");
  const { userId, productIds } = call.request;
  console.log("user ");
  console.log(userId);
  console.log("product_ids");
  console.log(productIds);

  Promise.all(
    productIds.map(id => {
      console.log("vamos a retornar esto");
      console.log(id);
      return new Promise((resolve, reject) => {
        productClient.GetProduct({ id }, (err, product) => {
          if (err) {
            console.error(`❌ Error al obtener producto ${id}:`, err.message);
            return reject(new Error(`Producto con ID ${id} no disponible`));
          }
          console.log("lets resolve");
          resolve(product);
          console.log("resolved");
        });
      });
    })
  )
    .then(productos => {
      console.log("entramos a then");
      const total = productos.reduce((acc, p) => acc + p.price, 0);

      const orderData = { userId, productIds, total };
      const order = createOrder(orderData);
      callback(null, order);
    })
    .catch((err) => {
      callback(err);
    });
}

function getOrderHandler(call, callback) {
  const order = getOrder(call.request.id);
  if (order) {
    console.log("✔️ Enviando respuesta gRPC:", JSON.stringify(order));
    callback(null, order);
  } else {
    callback(new Error('Pedido no encontrado'));
  }
}

// === Start gRPC Server ===

function main() {
  const server = new grpc.Server();
  server.addService(orderProto.OrderService.service, {
    CreateOrder: createOrderHandler,
    GetOrder: getOrderHandler,
  });

  server.bindAsync(ADDRESS, grpc.ServerCredentials.createInsecure(), () => {
    console.log(`🟢 OrderService escuchando en ${ADDRESS}`);
    server.start();

    // === First, test the user client call ===
    userClient.GetUser({ userId: 1 }, (err, userResp) => {
      if (err) {
        console.error(`❌ Error al obtener usuario:`, err.message);
      } else {
        console.log("User fetched (test):", userResp.users);

        // Only if the user is successfully fetched, call product service
        productClient.GetProduct({ id: "1" }, (err, product) => {
          if (err) {
            console.error(`❌ Error al obtener producto (test):`, err.message);
          } else {
            console.log("Product fetched (test):", product);
            // Simulate logic: check if user balance covers product price and then create order.
            const user = userResp.users[0];
            if (user.balance - product.price > 0) {
              const orderData = {
                user_id: user.userId,
                product_ids: ["1"], // Example: ordering product with ID "1"
                total: product.price
              };
              const order = createOrder(orderData);
              console.log("Order created (test):", order);

              const newBalance = user.balance - product.price;
              // Test updating the user balance
              userClient.UpdateUserBalance(
                { userId: 1, newBalance: newBalance },
                (err, updateResp) => {
                  if (err) {
                    console.error(`❌ Error updating user balance (test):`, err.message);
                  } else {
                    // <-- New: print the full JSON response of the updated user
                    console.log(
                      "Updated user info (test):\n" +
                        JSON.stringify(updateResp, null, 2)
                    );
                  }
                }
              );
            } else {
              console.error("Insufficient balance for product purchase (test).");
            }
          }
        });
      }
    });
  });
}

main();


orders.js:
import fs from 'fs';
import path from 'path';
import { fileURLToPath } from 'url';

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);
const ordersFilePath = path.join(__dirname, 'orders.json');

let ordersData = {};

// Función para cargar los datos
function loadOrdersFromFile() {
    try {
        if (fs.existsSync(ordersFilePath)) { // Verifica si el archivo existe
            const fileContent = fs.readFileSync(ordersFilePath, 'utf-8');
            ordersData = JSON.parse(fileContent);
            console.log("✔️ Datos de órdenes cargados desde orders.json");
        } else {
            console.warn("⚠️ Archivo orders.json no encontrado, iniciando con datos vacíos.");
            ordersData = {}; // Inicia vacío si no existe
        }
    } catch (error) {
        console.error(`❌ Error al cargar/parsear orders.json: ${error.message}`);
        // Considera qué hacer aquí. Salir puede ser drástico.
        process.exit(1);
    }
}

// Función para guardar los datos (¡Importante!)
function saveOrdersToFile() {
    try {
        // Convierte el objeto JS a string JSON (con indentación para legibilidad)
        const dataToSave = JSON.stringify(ordersData, null, 2);
        // Escribe síncronamente al archivo (sobrescribe el contenido anterior)
        fs.writeFileSync(ordersFilePath, dataToSave, 'utf-8');
        console.log("💾 Datos de órdenes guardados en orders.json");
    } catch (error) {
        console.error(`❌ Error al guardar orders.json: ${error.message}`);
        // Aquí podrías tener lógica de reintento o logging más avanzado
    }
}

// Carga los datos al iniciar
loadOrdersFromFile();

// Exporta la variable (que ahora se actualiza)
export const orders = ordersData;

export function createOrder({ userId, productIds, total }) {
    const id =String(Date.now());
    const order = {
        id,
        userId,
        productIds,
        total,
        status: 'CREATED',
    };
    orders[id] = order; // Modifica la copia en memoria
    console.log("ℹ️ Nueva orden creada (en memoria):", id);

    // *** Llama a guardar después de modificar ***
    saveOrdersToFile();

    return order;
}

// Retrieve an order by id.
export function getOrder(id) {
    // Tus logs de depuración aquí (son útiles)
    console.log("las ordenes son ", orders);
    console.log("entramos en getOrder con id:", id);
    console.log("Objeto recuperado:", orders[id]);
    console.log("====");
    // console.log(orders['1']) // Quita esto si ya no lo necesitas para depurar

    // Devuelve la orden correspondiente al ID solicitado
    return orders[id] || null; // Retorna null si no se encuentra
}
