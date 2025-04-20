Okay, let's break this down step by step, focusing on implementing the RabbitMQ consumption logic and fixing the order service issues.

**Overall Goal:**

1.  **Resilience:** When a microservice comes back online, it should process any pending requests from its RabbitMQ queue.
2.  **Order Service Logic:**
    *   Calculate the order total within the `order_service` by fetching product prices.
    *   Remove the `total` field from the incoming `CreateOrder` request (API Gateway -> Order Service).
    *   Deduct the calculated order total from the user's balance by calling the `user_service`.

---

**Phase 1: RabbitMQ Queue Consumption on Microservice Startup**

Each microservice (`order_service`, `product_service`, `user_service`) needs logic to connect to RabbitMQ upon starting and consume messages from its specific queue.

**Step 1.1: Add RabbitMQ Client Library (Node.js - for `order_service` & `product_service`)**

Navigate to `microservices/order_service` and `microservices/product_service` directories in your terminal and run:

```bash
npm install amqplib --save
```

**Step 1.2: Implement RabbitMQ Consumer Logic (Example for `order_service`)**

*   **File:** `microservices/order_service/server.js`

```javascript
import grpc from '@grpc/grpc-js';
import protoLoader from '@grpc/proto-loader';
import dotenv from 'dotenv';
import path from 'path';
import { fileURLToPath } from 'url';
import { createOrder, getOrder } from './orders.js';
import amqp from 'amqplib'; // Import amqplib

dotenv.config();

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);

// === Configuration ===
const ORDER_PROTO_PATH = path.join(__dirname, process.env.ORDER_PROTO_PATH || '../../libs/protobufs/order.proto'); // Adjust path if needed
const PRODUCT_PROTO_PATH = path.join(__dirname, process.env.PRODUCT_PROTO_PATH || '../../libs/protobufs/product.proto'); // Adjust path if needed
const USER_PROTO_PATH = path.join(__dirname, process.env.USER_PROTO_PATH || '../../libs/protobufs/users.proto'); // Adjust path if needed

const PRODUCT_SERVICE_URL = process.env.PRODUCT_SERVICE_URL || 'product-service:50053'; // Use service name from docker-compose
const USER_SERVICE_URL = process.env.USER_SERVICE_URL || 'user-service:50051'; // Use service name from docker-compose

const HOST = process.env.ORDER_SERVICE_HOST || '0.0.0.0';
const PORT = process.env.ORDER_SERVICE_PORT || '50054';
const ADDRESS = `${HOST}:${PORT}`;

// --- RabbitMQ Configuration ---
const RABBITMQ_URL = process.env.RABBITMQ_URL || 'amqp://guest:guest@rabbitmq:5672'; // Use service name from docker-compose
const ORDER_QUEUE = 'order-service-queue';
// --- End RabbitMQ Configuration ---

// === Load proto definitions ===
const orderDefinition = protoLoader.loadSync(ORDER_PROTO_PATH);
const orderProto = grpc.loadPackageDefinition(orderDefinition).order;

const productDefinition = protoLoader.loadSync(PRODUCT_PROTO_PATH);
const productProto = grpc.loadPackageDefinition(productDefinition).product;

const userDefinition = protoLoader.loadSync(USER_PROTO_PATH);
const userProto = grpc.loadPackageDefinition(userDefinition).usuario; // Ensure 'usuario' package name matches users.proto

// === Create gRPC clients ===
const productClient = new productProto.ProductService(
  PRODUCT_SERVICE_URL,
  grpc.credentials.createInsecure()
);

const userClient = new userProto.UserService( // Use the correct package name 'usuario'
  USER_SERVICE_URL,
  grpc.credentials.createInsecure()
);

// === gRPC Handlers (Modified - See Phase 2) ===
// function createOrderHandler(call, callback) { ... } // Will be modified later
// function getOrderHandler(call, callback) { ... } // Existing logic is okay for now

// Placeholder for modified createOrderHandler (Phase 2)
async function createOrderHandler(call, callback) {
    console.log("Received CreateOrder request:", call.request);
    const { userId, productIds } = call.request; // Total is removed

    if (!userId || !productIds || productIds.length === 0) {
        return callback({
            code: grpc.status.INVALID_ARGUMENT,
            message: "User ID and at least one Product ID are required.",
        });
    }

    try {
        // 1. Fetch product details
        const productPromises = productIds.map(id => {
            return new Promise((resolve, reject) => {
                console.log(`Fetching product with ID: ${id}`);
                productClient.GetProduct({ id }, (err, product) => {
                    if (err) {
                        console.error(`❌ Error fetching product ${id}:`, err.details || err.message);
                        // If a product isn't found or service fails, reject the order
                        return reject(new Error(`Product with ID ${id} not available or service error.`));
                    }
                    if (!product || !product.price) {
                        console.error(`❌ Product data invalid for ID ${id}:`, product);
                        return reject(new Error(`Invalid data received for product ID ${id}.`));
                    }
                    console.log(`✅ Product ${id} fetched:`, product);
                    resolve(product);
                });
            });
        });

        const products = await Promise.all(productPromises);
        console.log("All products fetched:", products);

        // 2. Calculate total
        const calculatedTotal = products.reduce((acc, p) => acc + p.price, 0);
        console.log(`Calculated Total: ${calculatedTotal}`);

        // 3. Deduct balance from User Service
        await new Promise((resolve, reject) => {
            const updateBalanceRequest = {
                userId: parseInt(userId, 10), // Ensure userId is an integer for Go service
                amountToDeduct: calculatedTotal // Pass the amount to deduct
            };
            console.log("Calling User Service UpdateUserBalance with:", updateBalanceRequest);
            userClient.UpdateUserBalance(updateBalanceRequest, (err, response) => { // Use correct method name
                if (err) {
                    console.error("❌ Error updating user balance:", err.details || err.message);
                    // Handle specific errors like insufficient funds if user_service provides them
                    if (err.code === grpc.status.FAILED_PRECONDITION) { // Example error code
                         return reject(new Error(`Insufficient balance for user ${userId}.`));
                    }
                    return reject(new Error(`Failed to update balance for user ${userId}: ${err.details || err.message}`));
                }
                console.log("✅ User balance updated successfully:", response);
                resolve(response);
            });
        });

        // 4. Create and save the order (only if balance deduction succeeded)
        const orderData = { userId, productIds, total: calculatedTotal }; // Use calculated total
        const order = createOrder(orderData); // Assuming createOrder saves to orders.json
        console.log("✅ Order created successfully:", order);
        callback(null, order); // Send successful response

    } catch (error) {
        console.error("❌ Failed to create order:", error.message);
        // Determine appropriate gRPC error status
        let statusCode = grpc.status.INTERNAL;
        if (error.message.includes("Product with ID") || error.message.includes("Invalid data")) {
             statusCode = grpc.status.NOT_FOUND; // Or FAILED_PRECONDITION
        } else if (error.message.includes("Insufficient balance")) {
             statusCode = grpc.status.FAILED_PRECONDITION;
        } else if (error.message.includes("Failed to update balance")) {
             statusCode = grpc.status.UNAVAILABLE; // User service might be down
        }

        callback({
            code: statusCode,
            message: error.message,
        });
    }
}


function getOrderHandler(call, callback) {
    const order = getOrder(call.request.id);
    if (order) {
        console.log("✔️ Sending GetOrder response:", JSON.stringify(order));
        callback(null, order);
    } else {
        console.error(`❌ Order with ID ${call.request.id} not found.`);
        callback({
            code: grpc.status.NOT_FOUND, // Use standard gRPC status codes
            message: 'Order not found',
        });
    }
}


// === RabbitMQ Consumer Function ===
async function startRabbitMQConsumer() {
    try {
        const connection = await amqp.connect(RABBITMQ_URL);
        const channel = await connection.createChannel();
        await channel.assertQueue(ORDER_QUEUE, { durable: true }); // Ensure queue exists and is durable

        console.log(`[*] Waiting for messages in ${ORDER_QUEUE}. To exit press CTRL+C`);

        channel.consume(ORDER_QUEUE, async (msg) => {
            if (msg !== null) {
                const messageContent = msg.content.toString();
                console.log(`[x] Received message from ${ORDER_QUEUE}: ${messageContent}`);
                try {
                    // Attempt to parse the message as JSON (assuming POST requests are JSON)
                    const requestData = JSON.parse(messageContent);
                    console.log("Parsed request data:", requestData);

                    // Simulate the gRPC call based on parsed data
                    // This assumes queued messages are for createOrder
                    // You might need more sophisticated logic if GET requests are also queued
                    if (requestData.userId && requestData.productIds) {
                        // Simulate the gRPC call object expected by createOrderHandler
                        const call = {
                            request: {
                                userId: requestData.userId,
                                productIds: requestData.productIds
                                // DO NOT include total - it will be calculated
                            }
                        };

                        // Promisify the handler call to use async/await
                        await new Promise((resolve, reject) => {
                            createOrderHandler(call, (err, response) => {
                                if (err) {
                                     console.error("Error processing queued message:", err);
                                     reject(err); // Reject the promise on error
                                } else {
                                     console.log("Successfully processed queued message:", response);
                                     resolve(response); // Resolve the promise on success
                                }
                            });
                         });
                         // Only acknowledge if processing was successful
                         channel.ack(msg);
                         console.log(`[x] Acknowledged message`);

                    } else {
                         console.warn(" [!] Received message doesn't look like a valid createOrder request:", requestData);
                         // Decide how to handle invalid messages: ack, nack, or move to dead-letter queue
                         channel.ack(msg); // Acknowledge for now to avoid infinite loops
                    }

                } catch (e) {
                     console.error(` [!] Error processing or parsing message: ${e.message}. Message content: ${messageContent}`);
                     // Do NOT acknowledge the message - let RabbitMQ handle redelivery/dead-lettering
                     // channel.nack(msg, false, false); // nack without requeueing immediately
                     // For simplicity now, we just log the error and let the ack timeout potentially handle it
                     // A robust solution would involve nack and potentially a dead-letter queue.
                     // We won't ack here, so it might get redelivered after visibility timeout.
                }
            }
        }, {
            noAck: false // IMPORTANT: We need manual acknowledgement
        });

    } catch (error) {
        console.error(`[!] Failed to connect or consume from RabbitMQ: ${error.message}`);
        // Implement retry logic here if desired
        console.log("Retrying RabbitMQ connection in 5 seconds...");
        setTimeout(startRabbitMQConsumer, 5000); // Simple retry
    }
}


// === Start gRPC Server & RabbitMQ Consumer ===
function main() {
    const server = new grpc.Server();
    server.addService(orderProto.OrderService.service, {
        CreateOrder: createOrderHandler, // Use the modified handler
        GetOrder: getOrderHandler,
    });

    server.bindAsync(ADDRESS, grpc.ServerCredentials.createInsecure(), (err, port) => {
       if (err) {
           console.error(`❌ Failed to bind gRPC server: ${err.message}`);
           process.exit(1);
       }
        console.log(`🟢 OrderService gRPC server listening on ${ADDRESS}`);
        server.start();

        // Start the RabbitMQ consumer AFTER the server starts listening
        startRabbitMQConsumer();
    });

    // Remove the old test client calls from main()
    // userClient.GetUser(...) and productClient.GetProduct(...) test calls are removed.
}

main();

```

*   **Explanation:**
    *   Imports `amqplib`.
    *   Adds RabbitMQ URL and Queue Name configuration.
    *   `startRabbitMQConsumer`:
        *   Connects to RabbitMQ.
        *   Creates a channel.
        *   Asserts the queue exists (and is durable).
        *   Starts consuming messages (`channel.consume`).
        *   `noAck: false`: This is crucial. It means we must manually acknowledge (`channel.ack(msg)`) successful processing. If the consumer crashes or fails *before* `ack`, RabbitMQ will re-queue the message for another consumer (or the same one when it restarts).
        *   Parses the message content (assuming JSON for POST requests).
        *   Calls the appropriate service logic (`createOrderHandler` in this example). **Important:** It simulates the `call` object that the gRPC handler expects.
        *   Calls `channel.ack(msg)` *only* after the `createOrderHandler` completes successfully.
        *   Includes basic error handling and a simple retry mechanism for the connection.
    *   `main`: Calls `startRabbitMQConsumer()` after the gRPC server successfully binds.

**Step 1.3: Repeat for `product_service`**

Apply the same pattern to `microservices/product_service/server.js`:

1.  Add `amqplib` import.
2.  Add RabbitMQ config (URL, `PRODUCT_QUEUE = 'product-service-queue'`).
3.  Create a `startRabbitMQConsumer` function adapted for product requests (it will likely receive just a product ID path like `/api/products/1`). You'll need to parse the ID from the message string and call `getProduct`.
4.  Call this consumer function in `main` after the server starts. Remember `noAck: false` and `channel.ack(msg)`.

**Step 1.4: Implement RabbitMQ Consumer Logic (Go - for `user_service`)**

*   **File:** `microservices/user_service/main.go` (or create a dedicated `consumer/consumer.go` package)

1.  **Add Dependency:**
    ```bash
    cd microservices/user_service
    go get github.com/rabbitmq/amqp091-go # Official RabbitMQ Go client
    ```

2.  **Modify `main.go`:**

```go
package main

import (
	"context"
	"fmt"
	"log"
	"net"
	"net/http"
	"os"
	"os/signal"
	"syscall"
	"time" // Import time package

	"github.com/joho/godotenv"
	amqp "github.com/rabbitmq/amqp091-go" // Import RabbitMQ client
	"google.golang.org/grpc"
	"google.golang.org/grpc/reflection"

	grpcHandler "github.com/yourusername/yourproject/microservices/user_service/handler/user" // Adjust import path
	userPb "github.com/yourusername/yourproject/microservices/user_service/genproto/users"     // Adjust import path
	"github.com/yourusername/yourproject/microservices/user_service/service"                  // Adjust import path
	"github.com/yourusername/yourproject/microservices/user_service/storage/jsondb"           // Adjust import path
)

const (
	defaultHTTPPort = "8080"
	defaultGRPCPort = "50051"
	// --- RabbitMQ Configuration ---
	defaultRabbitMQURL = "amqp://guest:guest@rabbitmq:5672/"
	userQueueName      = "user-service-queue"
	// --- End RabbitMQ Configuration ---
)

// failOnError helper function for RabbitMQ errors
func failOnError(err error, msg string) {
	if err != nil {
		log.Panicf("%s: %s", msg, err)
	}
}

// --- RabbitMQ Consumer Function ---
func startRabbitMQConsumer(userService *service.UserService, grpcHandlerInstance *grpcHandler.UserHandler) {
	rabbitMQURL := os.Getenv("RABBITMQ_URL")
	if rabbitMQURL == "" {
		rabbitMQURL = defaultRabbitMQURL
	}

	// Retry loop for connection
	var conn *amqp.Connection
	var err error
	for i := 0; i < 5; i++ { // Retry 5 times
		conn, err = amqp.Dial(rabbitMQURL)
		if err == nil {
			break // Success
		}
		log.Printf("Failed to connect to RabbitMQ: %v. Retrying in 5 seconds...", err)
		time.Sleep(5 * time.Second)
	}
	if err != nil {
		log.Panicf("Failed to connect to RabbitMQ after multiple retries: %s", err)
		return // Exit if connection fails definitively
	}
	defer conn.Close()
	log.Println("✅ Connected to RabbitMQ")

	ch, err := conn.Channel()
	failOnError(err, "Failed to open a channel")
	defer ch.Close()

	q, err := ch.QueueDeclare(
		userQueueName, // name
		true,          // durable
		false,         // delete when unused
		false,         // exclusive
		false,         // no-wait
		nil,           // arguments
	)
	failOnError(err, "Failed to declare a queue")

	msgs, err := ch.Consume(
		q.Name, // queue
		"",     // consumer
		false,  // auto-ack -> SET TO FALSE FOR MANUAL ACK
		false,  // exclusive
		false,  // no-local
		false,  // no-wait
		nil,    // args
	)
	failOnError(err, "Failed to register a consumer")

	var forever chan struct{}

	go func() {
		for d := range msgs {
			log.Printf("[x] Received a message from %s: %s", userQueueName, d.Body)
			messageBody := string(d.Body)

			// --- Processing Logic ---
			// Example: Assume message is a user ID path like "/api/users/1"
			// More robust parsing needed if messages can be different formats (e.g., JSON for create)
			var userID int
			n, err := fmt.Sscanf(messageBody, "/api/users/%d", &userID)
			if err != nil || n != 1 {
				log.Printf("[!] Error parsing user ID from message '%s': %v. Skipping.", messageBody, err)
				// Acknowledge invalid messages to prevent reprocessing loops
				err = d.Ack(false) // Ack the message
                if err != nil {
                    log.Printf("Failed to acknowledge invalid message: %s", err)
                }
				continue // Move to the next message
			}

			// Simulate the gRPC GetUser call
			req := &userPb.GetUserRequest{UserId: int32(userID)}
			_, err = grpcHandlerInstance.GetUser(context.Background(), req) // Use the actual handler instance

			if err != nil {
				log.Printf(" [!] Error processing queued GetUser request for ID %d: %v", userID, err)
				// Consider Nack-ing with requeue=false for persistent errors
				// For now, we don't Ack, letting RabbitMQ redeliver after timeout
                 // err = d.Nack(false, false) // Nack without requeue
                 // if err != nil {
                 //    log.Printf("Failed to Nack message: %s", err)
                 // }
			} else {
				log.Printf("✅ Successfully processed queued GetUser request for ID %d", userID)
				// Acknowledge the message only on success
				err = d.Ack(false) // Ack the message
                if err != nil {
                     log.Printf("Failed to acknowledge message: %s", err)
                     // This is tricky, the operation succeeded but ack failed. Might lead to double processing.
                }
			}
			// --- End Processing Logic ---
		}
	}()

	log.Printf("[*] Waiting for messages in %s. To exit press CTRL+C", q.Name)
	<-forever // Keep the consumer running
}

func main() {
	_ = godotenv.Load() // Load .env file, ignore error if it doesn't exist

	// --- Service Setup ---
	userJSONDB, err := jsondb.NewUserJSONDB("users.json") // Load from users.json
	if err != nil {
		log.Fatalf("Failed to initialize user JSON DB: %v", err)
	}
	userService := service.NewUserService(userJSONDB)
	userGRPCHandler := grpcHandler.NewUserHandler(userService) // Create the handler instance

	// --- gRPC Server ---
	grpcPort := os.Getenv("USER_SERVICE_GRPCPORT")
	if grpcPort == "" {
		grpcPort = defaultGRPCPort
	}
	grpcAddr := fmt.Sprintf(":%s", grpcPort)

	lis, err := net.Listen("tcp", grpcAddr)
	if err != nil {
		log.Fatalf("Failed to listen for gRPC: %v", err)
	}
	grpcServer := grpc.NewServer()
	userPb.RegisterUserServiceServer(grpcServer, userGRPCHandler) // Register the handler
	reflection.Register(grpcServer)                               // Enable gRPC reflection

	log.Printf("🟢 User Service gRPC server listening on %s", grpcAddr)
	go func() {
		if err := grpcServer.Serve(lis); err != nil {
			log.Fatalf("Failed to serve gRPC: %v", err)
		}
	}()

	// --- Start RabbitMQ Consumer (pass necessary dependencies) ---
	go startRabbitMQConsumer(userService, userGRPCHandler) // Start in a goroutine

	// --- HTTP Server (Optional - Keep if needed) ---
	httpPort := os.Getenv("USER_SERVICE_HTTPPORT")
	if httpPort == "" {
		httpPort = defaultHTTPPort
	}
	httpAddr := fmt.Sprintf(":%s", httpPort)
	// Setup HTTP routes if needed...
	// httpServer := &http.Server{Addr: httpAddr, Handler: yourMux}
	// go func() {
	//  log.Printf("🟢 User Service HTTP server listening on %s", httpAddr)
	//  if err := httpServer.ListenAndServe(); err != http.ErrServerClosed {
	//      log.Fatalf("Failed to serve HTTP: %v", err)
	//  }
	// }()

	// --- Graceful Shutdown ---
	quit := make(chan os.Signal, 1)
	signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
	<-quit
	log.Println("Shutting down servers...")

	// Shutdown gRPC server
	grpcServer.GracefulStop()
	log.Println("gRPC server stopped.")

	// Shutdown HTTP server (if running)
	// ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	// defer cancel()
	// if err := httpServer.Shutdown(ctx); err != nil {
	//  log.Printf("HTTP server shutdown error: %v", err)
	// }
	// log.Println("HTTP server stopped.")
}

```

*   **Explanation (Go):**
    *   Imports the RabbitMQ client.
    *   Adds RabbitMQ config constants.
    *   `startRabbitMQConsumer`:
        *   Connects, opens channel, declares queue (similar to Node.js).
        *   `ch.Consume` with `auto-ack` set to `false`.
        *   Runs the message handling loop in a goroutine.
        *   Parses the message (example assumes `/api/users/ID` format, adjust as needed).
        *   Calls the *actual* gRPC handler method (`grpcHandlerInstance.GetUser`) to process the request. **Crucially, you need to pass the instantiated gRPC handler (`userGRPCHandler`) to the consumer function.**
        *   Calls `d.Ack(false)` on success.
        *   Handles parsing errors by logging and acknowledging (to avoid loops).
        *   Handles processing errors by logging (and potentially `Nack`-ing).
        *   Uses a channel (`forever`) to keep the consumer running indefinitely.
    *   `main`:
        *   Creates the service and handler instances.
        *   Starts the gRPC server.
        *   Starts the `startRabbitMQConsumer` in a separate goroutine, passing the handler instance.
        *   Includes graceful shutdown logic.

---

**Phase 2: Fixing Order Service Logic (Total Calculation & Balance Deduction)**

**Step 2.1: Modify `order.proto`**

*   **File:** `libs/protobufs/order.proto`

```protobuf
syntax = "proto3";

package order;

option java_package = "order"; // Ensure Java package option is present if needed by API gateway build
option java_multiple_files = true; // Common Java option

service OrderService {
  rpc CreateOrder (OrderRequest) returns (OrderResponse);
  rpc GetOrder (OrderByIdRequest) returns (OrderResponse);
}

// REMOVE total from OrderRequest
message OrderRequest {
  string user_id = 1;
  repeated string product_ids = 2;
  // float total = 3; // REMOVED
}

message OrderByIdRequest {
  string id = 1;
}

message OrderResponse {
  string id = 1;
  string user_id = 2;
  repeated string product_ids = 3;
  float total = 4; // Keep total in the response
  string status = 5;
}

```

*   **Action:** Remove the `total` field from the `OrderRequest` message. Keep it in `OrderResponse`.
*   **Recompile Protos:** You need to regenerate the gRPC code for all services that use this proto:
    *   **API Gateway (Java):** Run your Maven build command (e.g., `mvn clean install` or similar) in the `api-gateway` directory. This should trigger the protobuf plugin.
    *   **Order Service (Node.js):** No explicit recompilation needed for Node.js with `@grpc/proto-loader`, it loads dynamically.
    *   *(If any other service used order.proto, recompile there too)*

**Step 2.2: Modify `users.proto` (Add Balance Deduction)**

*   **File:** `libs/protobufs/users.proto`

```protobuf
syntax = "proto3";

package usuario; // Using 'usuario' as package name based on your API Gateway code

option go_package = "github.com/yourusername/yourproject/microservices/user_service/genproto/users"; // Adjust Go package path
option java_package = "usuario"; // Ensure Java package option is present if needed by API gateway build
option java_multiple_files = true; // Common Java option


message User {
  int32 userId = 1;
  string name = 2;
  string email = 3;
  float balance = 4; // Assuming user has a balance field
}

// Request for GetUser
message GetUserRequest {
  int32 userId = 1;
}

// Response for GetUser and potentially UpdateUserBalance
message UserResponse { // Renamed from GetUserResponse for broader use
  User user = 1; // Changed from repeated users to single user for GetUser and UpdateUserBalance
}

// Request for updating balance
message UpdateUserBalanceRequest {
  int32 userId = 1;
  float amount_to_deduct = 2; // Use amount to deduct for better idempotency/concurrency
}

// Response for UpdateUserBalance (could potentially reuse UserResponse or have a simple success/failure message)
// Using UserResponse to return the updated user state.
// message UpdateUserBalanceResponse {
//   bool success = 1;
//   string message = 2;
//   User updated_user = 3; // Optional: return updated user
// }


service UserService {
  rpc GetUser(GetUserRequest) returns (UserResponse);
  // Add the UpdateUserBalance RPC method
  rpc UpdateUserBalance(UpdateUserBalanceRequest) returns (UserResponse); // Returning updated user info
}
```

*   **Action:**
    *   Added `UpdateUserBalanceRequest` message with `userId` and `amount_to_deduct`. Using deduction amount is generally safer than sending the *new* balance.
    *   Added the `UpdateUserBalance` RPC method to the `UserService` definition.
    *   Modified `GetUserResponse` to `UserResponse` and changed `repeated User users = 1;` to `User user = 1;` for simplicity, assuming `GetUser` fetches a single user and `UpdateUserBalance` returns the state of the updated user. **Adjust this if your `GetUser` must return multiple users.**
*   **Recompile Protos:**
    *   **API Gateway (Java):** `mvn clean install` in `api-gateway`.
    *   **Order Service (Node.js):** No recompilation needed.
    *   **User Service (Go):**
        ```bash
        cd microservices/user_service
        # Make sure protoc and protoc-gen-go/protoc-gen-go-grpc are installed and in PATH
        protoc --go_out=. --go-grpc_out=. ../../libs/protobufs/users.proto
        ```
        *(Adjust the path to `users.proto` if necessary)*

**Step 2.3: Implement `UpdateUserBalance` in `user_service` (Go)**

*   **File:** `microservices/user_service/service/user.go`

```go
package service

import (
	"context"
	"errors" // Import errors package
	"fmt"    // Import fmt for errors

	userPb "github.com/yourusername/yourproject/microservices/user_service/genproto/users" // Adjust import path
	"github.com/yourusername/yourproject/microservices/user_service/storage"              // Adjust import path
)

type UserService struct {
	userPb.UnimplementedUserServiceServer // Embed for forward compatibility
	storage                             storage.UserStorage
}

func NewUserService(storage storage.UserStorage) *UserService {
	return &UserService{storage: storage}
}

func (s *UserService) GetUser(ctx context.Context, req *userPb.GetUserRequest) (*userPb.UserResponse, error) {
	user, err := s.storage.GetUser(ctx, req.GetUserId())
	if err != nil {
		// Handle storage errors (e.g., not found)
		// Consider mapping storage errors to gRPC status codes in the handler
		return nil, err
	}
	return &userPb.UserResponse{User: user}, nil
}

// Implement UpdateUserBalance method
func (s *UserService) UpdateUserBalance(ctx context.Context, req *userPb.UpdateUserBalanceRequest) (*userPb.UserResponse, error) {
	userId := req.GetUserId()
	amountToDeduct := req.GetAmountToDeduct()

	if amountToDeduct <= 0 {
		return nil, errors.New("deduction amount must be positive")
	}

	// --- IMPORTANT: Add locking mechanism here if using concurrent storage (like a DB) ---
	// For simple JSON, this might be okay, but prone to race conditions if multiple requests modify the same user.
	// Consider using mutexes or database-level locking.

	user, err := s.storage.GetUser(ctx, userId)
	if err != nil {
		return nil, fmt.Errorf("user %d not found: %w", userId, err)
	}

	if user.Balance < amountToDeduct {
		// Use fmt.Errorf for structured errors if needed, or just errors.New
		return nil, fmt.Errorf("insufficient balance for user %d (has %.2f, needs %.2f)", userId, user.Balance, amountToDeduct)
	}

	// Update balance
	user.Balance -= amountToDeduct

	// Save updated user
	updatedUser, err := s.storage.UpdateUser(ctx, user) // Assuming UpdateUser saves and returns the user
	if err != nil {
		return nil, fmt.Errorf("failed to update balance for user %d: %w", userId, err)
	}

	// Return the updated user information
	return &userPb.UserResponse{User: updatedUser}, nil
}

// --- Interface for storage (Example) ---
// You should already have this defined in your storage package
// package storage
// type UserStorage interface {
//  GetUser(ctx context.Context, id int32) (*userPb.User, error)
//  UpdateUser(ctx context.Context, user *userPb.User) (*userPb.User, error)
//  // ... other methods
// }
```

*   **File:** `microservices/user_service/handler/user/grpc.go`

```go
package grpc

import (
	"context"
	"errors"       // Import errors
	"log"          // Import log
	"strconv"      // Import strconv

	userPb "github.com/yourusername/yourproject/microservices/user_service/genproto/users" // Adjust import path
	"github.com/yourusername/yourproject/microservices/user_service/service"              // Adjust import path
	"google.golang.org/grpc/codes"                                                        // Import codes
	"google.golang.org/grpc/status"                                                       // Import status
)

type UserHandler struct {
	service *service.UserService
	userPb.UnimplementedUserServiceServer // Embed for forward compatibility
}

func NewUserHandler(service *service.UserService) *UserHandler {
	return &UserHandler{service: service}
}

// GetUser handles the gRPC request
func (h *UserHandler) GetUser(ctx context.Context, req *userPb.GetUserRequest) (*userPb.UserResponse, error) {
	if req.GetUserId() <= 0 {
		log.Printf("Received invalid user ID: %d", req.GetUserId())
		return nil, status.Error(codes.InvalidArgument, "Invalid User ID provided")
	}
	log.Printf("gRPC GetUser called for ID: %d", req.GetUserId())
	resp, err := h.service.GetUser(ctx, req)
	if err != nil {
		log.Printf("Error in GetUser service for ID %d: %v", req.GetUserId(), err)
		// Example: Map storage "not found" error to gRPC NotFound
		if errors.Is(err, service.ErrNotFound) { // Assuming your service layer defines ErrNotFound
			return nil, status.Errorf(codes.NotFound, "User with ID %d not found", req.GetUserId())
		}
		// Generic internal error for other issues
		return nil, status.Error(codes.Internal, "Failed to retrieve user")
	}
	log.Printf("gRPC GetUser successful for ID: %d", req.GetUserId())
	return resp, nil
}

// UpdateUserBalance handles the gRPC request
func (h *UserHandler) UpdateUserBalance(ctx context.Context, req *userPb.UpdateUserBalanceRequest) (*userPb.UserResponse, error) {
	userId := req.GetUserId()
	amount := req.GetAmountToDeduct()
	log.Printf("gRPC UpdateUserBalance called for User ID: %d, Amount: %.2f", userId, amount)

	if userId <= 0 {
		log.Printf("Received invalid user ID for balance update: %d", userId)
		return nil, status.Error(codes.InvalidArgument, "Invalid User ID provided")
	}
	if amount <= 0 {
		log.Printf("Received invalid amount for balance update: %.2f", amount)
		return nil, status.Error(codes.InvalidArgument, "Deduction amount must be positive")
	}

	resp, err := h.service.UpdateUserBalance(ctx, req)
	if err != nil {
		log.Printf("Error in UpdateUserBalance service for ID %d: %v", userId, err)
		// Map specific business logic errors to gRPC codes
		if err.Error() == "deduction amount must be positive" { // Example check
			return nil, status.Error(codes.InvalidArgument, err.Error())
		} else if err.Error() == "insufficient balance for user "+strconv.Itoa(int(userId)) { // Example check
             return nil, status.Errorf(codes.FailedPrecondition, "Insufficient balance for user %d", userId) // Use FailedPrecondition for business rule violations
        } else if errors.Is(err, service.ErrNotFound) { // Check if user was not found
            return nil, status.Errorf(codes.NotFound, "User with ID %d not found", userId)
        }
		// Generic internal error
		return nil, status.Errorf(codes.Internal, "Failed to update user balance: %v", err)
	}

	log.Printf("gRPC UpdateUserBalance successful for ID: %d. New balance: %.2f", userId, resp.User.Balance)
	return resp, nil
}


```

*   **Action:**
    *   Implement the `UpdateUserBalance` method in the `UserService` struct (in `service/user.go`). This involves fetching the user, checking the balance, updating it, and saving the user back to storage. **Crucially, add error handling for insufficient balance.**
    *   Implement the corresponding handler method in `handler/user/grpc.go`. This maps the service logic call to the gRPC request/response and translates service errors (like insufficient balance) into appropriate gRPC status codes (`codes.FailedPrecondition` is suitable for business rule violations like insufficient funds).
    *   Ensure your `storage` interface and its implementation (`jsondb` or other) have an `UpdateUser` method.

**Step 2.4: Modify `order_service/server.js` (Use New Logic)**

*   **File:** `microservices/order_service/server.js`
*   **Action:** Replace the `createOrderHandler` function with the updated version provided in **Step 1.2**. This new version:
    *   Does *not* expect `total` in the request.
    *   Fetches each product using the `productClient`.
    *   Calculates the `total` from the fetched product prices.
    *   Calls the `userClient.UpdateUserBalance` method *before* creating the order locally.
    *   Handles errors from both product fetching and balance update.
    *   Only creates and returns the order if all steps succeed.

**Step 2.5: Modify API Gateway `GatewayConfig.java`**

*   **File:** `api-gateway/src/main/java/com/eafit/api_gateway/config/GatewayConfig.java`
*   **Action:** Update the `order-service-create` route filter to *not* parse or send the `total`.

```java
// ... other imports ...
import order.Order.OrderRequest; // Make sure OrderRequest is imported

// ... inside GatewayConfig class ...

@Bean
public RouteLocator customRouteLocator(RouteLocatorBuilder builder) {
    return builder.routes()
        // ... other routes (user-service, product-service, order-service GET) ...

        .route("order-service-create", r -> r
            .path("/api/orders").and().method("POST")
            .filters(f -> f.filter((exchange, chain) -> {
                System.out.println("Entering POST /api/orders filter");
                return DataBufferUtils.join(exchange.getRequest().getBody())
                  .flatMap(dataBuffer -> {
                      byte[] bytes = new byte[dataBuffer.readableByteCount()];
                      dataBuffer.read(bytes);
                      DataBufferUtils.release(dataBuffer);
                      String requestBodyJson = new String(bytes, StandardCharsets.UTF_8); // Keep raw JSON for queueing on error
                      System.out.println("Request Body: " + requestBodyJson);

                      try {
                          ObjectMapper mapper = new ObjectMapper();
                          JsonNode json = mapper.readTree(bytes);
                          String userId = json.get("userId").asText();
                          List<String> productIds = mapper.convertValue(
                            json.get("productIds"),
                            new TypeReference<List<String>>() {}
                          );
                          // float total = (float) json.get("total").asDouble(); // REMOVED - Total is no longer sent

                          if (userId == null || userId.isEmpty() || productIds == null || productIds.isEmpty()) {
                              System.err.println("Missing userId or productIds in request");
                              exchange.getResponse().setStatusCode(HttpStatus.BAD_REQUEST);
                              // Optionally write a meaningful error message
                              String errorJson = "{\"error\": \"userId and productIds are required\"}";
                              return exchange.getResponse().writeWith(
                                  Mono.just(exchange.getResponse().bufferFactory().wrap(errorJson.getBytes(StandardCharsets.UTF_8)))
                              );
                          }

                          System.out.println("Parsed userId: " + userId);
                          System.out.println("Parsed productIds: " + productIds);

                          // Call gRPC createOrder (without total)
                          // Ensure OrderServiceClient's createOrder method is updated
                          var response = orderServiceClient.createOrder(userId, productIds);

                          System.out.println("📦 gRPC createOrder response proto object:");
                          System.out.println(response.toString());

                          String responseJson = JsonFormat.printer().print(response);
                          System.out.println("🔸 Response JSON to send to client:");
                          System.out.println(responseJson);

                          exchange.getResponse().setStatusCode(HttpStatus.CREATED); // 201
                          exchange.getResponse().getHeaders().add("Content-Type", "application/json");
                          return exchange.getResponse().writeWith(
                              Mono.just(exchange.getResponse().bufferFactory().wrap(responseJson.getBytes(StandardCharsets.UTF_8)))
                          ).then(Mono.fromRunnable(() -> System.out.println("Response sent successfully")));

                      } catch (StatusRuntimeException e) { // Catch gRPC specific exceptions
                           System.err.println("gRPC Error calling order service: " + e.getStatus());
                           // Check specific gRPC status codes from order service
                           HttpStatus responseStatus = HttpStatus.INTERNAL_SERVER_ERROR; // Default
                           String errorMessage = "Failed to process order due to an internal error.";

                           if (e.getStatus().getCode() == io.grpc.Status.Code.NOT_FOUND) {
                               responseStatus = HttpStatus.BAD_REQUEST; // e.g., Product not found
                               errorMessage = "Failed to create order: " + e.getStatus().getDescription(); // Use description from error
                           } else if (e.getStatus().getCode() == io.grpc.Status.Code.FAILED_PRECONDITION) {
                               responseStatus = HttpStatus.BAD_REQUEST; // e.g., Insufficient balance
                               errorMessage = "Failed to create order: " + e.getStatus().getDescription();
                           } else if (e.getStatus().getCode() == io.grpc.Status.Code.UNAVAILABLE) {
                               responseStatus = HttpStatus.SERVICE_UNAVAILABLE; // Microservice potentially down
                               errorMessage = "Order service is temporarily unavailable.";
                               // Enqueue request if service is unavailable
                               System.out.println("Order service unavailable, queueing request: " + requestBodyJson);
                               rabbitMQService.sendToQueue("order-service-queue", requestBodyJson); // Use the raw JSON body
                               responseStatus = HttpStatus.ACCEPTED; // Return 202 Accepted as it's queued
                               errorMessage = errorJson; // Use the standard queuing message

                           } else {
                               // Log other gRPC errors
                               System.err.println("Unhandled gRPC Error: " + e.getStatus());
                           }

                           exchange.getResponse().setStatusCode(responseStatus);
                           exchange.getResponse().getHeaders().add("Content-Type", "application/json");
                           return exchange.getResponse().writeWith(
                             Mono.just(exchange.getResponse().bufferFactory().wrap(errorMessage.getBytes(StandardCharsets.UTF_8)))
                           );

                      } catch (Exception e) {
                          // Catch general exceptions (like JSON parsing) and potentially queue
                          System.err.println("General Error processing order request: " + e.getMessage());
                          e.printStackTrace(); // Log the full stack trace

                          // Enqueue the original request body on general failure as well? Maybe only for specific types.
                          // For now, let's queue only on UNAVAILABLE gRPC error or if explicitly decided.
                          // rabbitMQService.sendToQueue("order-service-queue", requestBodyJson);

                          exchange.getResponse().setStatusCode(HttpStatus.INTERNAL_SERVER_ERROR);
                          exchange.getResponse().getHeaders().add("Content-Type", "application/json");
                          String errorResp = "{\"error\": \"An unexpected error occurred.\"}";
                          return exchange.getResponse().writeWith(
                            Mono.just(exchange.getResponse().bufferFactory().wrap(errorResp.getBytes(StandardCharsets.UTF_8)))
                          );
                      }
                  });
            }))
            .uri("no://op"))
        .build();
}

    // ... Queue Beans ...
}
```

*   **Action:** Removed the parsing and usage of the `total` field from the JSON request body when calling `orderServiceClient.createOrder`. Also improved error handling to catch `StatusRuntimeException` from gRPC calls, check specific status codes (like `FAILED_PRECONDITION` for insufficient balance, `NOT_FOUND` for product issues, `UNAVAILABLE` for queuing), and return more appropriate HTTP status codes and messages to the client. The request is queued *only* if the error indicates the service is unavailable or if a general exception occurs where queuing makes sense.

**Step 2.6: Modify API Gateway `OrderServiceClient.java`**

*   **File:** `api-gateway/src/main/java/com/eafit/api_gateway/grpc/OrderServiceClient.java`
*   **Action:** Update the `createOrder` method signature to remove the `total` parameter.

```java
package com.eafit.api_gateway.grpc;

import io.grpc.ManagedChannel;
import io.grpc.ManagedChannelBuilder;
import io.grpc.StatusRuntimeException; // Import StatusRuntimeException

import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Service;

import order.OrderServiceGrpc;
import order.Order.OrderRequest; // Import OrderRequest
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
    try {
        this.channel = ManagedChannelBuilder.forAddress(orderServiceHost, orderServicePort)
            .usePlaintext() // Use TLS in production
            .build();
        blockingStub = OrderServiceGrpc.newBlockingStub(this.channel);
        System.out.println("gRPC OrderServiceClient initialized for " + orderServiceHost + ":" + orderServicePort);
    } catch (Exception e) {
        System.err.println("Failed to initialize OrderServiceClient: " + e.getMessage());
        // Handle initialization failure appropriately, maybe prevent application startup
    }
  }

  // Update method signature - remove total
  public OrderResponse createOrder(String userId, List<String> productIds) throws StatusRuntimeException { // Throw gRPC exception
    System.out.println("Building OrderRequest with UserID: " + userId + ", ProductIDs: " + productIds);
    OrderRequest request = OrderRequest.newBuilder()
        .setUserId(userId)
        .addAllProductIds(productIds)
        // .setTotal(total) // REMOVED
        .build();
    System.out.println("Sending createOrder request: " + request.toString());
    try {
        OrderResponse response = blockingStub.createOrder(request);
        System.out.println("Received createOrder response: " + response.toString());
        return response;
    } catch (StatusRuntimeException e) {
        System.err.println("gRPC Error calling createOrder: " + e.getStatus());
        throw e; // Re-throw the exception to be handled by the caller (GatewayConfig filter)
    }
  }

  public OrderResponse getOrder(String orderId) throws StatusRuntimeException { // Throw gRPC exception
      System.out.println("Building OrderByIdRequest with ID: " + orderId);
      OrderByIdRequest request = OrderByIdRequest.newBuilder()
          .setId(orderId)
          .build();
      System.out.println("Sending getOrder request: " + request.toString());
      try {
          OrderResponse response = blockingStub.getOrder(request);
          System.out.println("Received getOrder response: " + response.toString());
          return response;
      } catch (StatusRuntimeException e) {
          System.err.println("gRPC Error calling getOrder: " + e.getStatus());
          throw e; // Re-throw the exception
      }
  }

   @PreDestroy
   public void shutdown() {
     if (channel!= null && !channel.isShutdown()) { // Check if not already shut down
       System.out.println("Shutting down gRPC OrderServiceClient channel...");
       try {
         channel.shutdown().awaitTermination(5, TimeUnit.SECONDS);
         System.out.println("gRPC OrderServiceClient channel shut down successfully.");
       } catch (InterruptedException e) {
         System.err.println("Error shutting down gRPC OrderServiceClient channel: " + e.getMessage());
         // Force shutdown if interrupted
         channel.shutdownNow();
         Thread.currentThread().interrupt(); // Restore the interrupted status
       }
     }
   }
}
```

*   **Action:** Removed the `float total` parameter. Added `throws StatusRuntimeException` to the method signatures and re-throw the caught gRPC exception so the `GatewayConfig` filter can handle it properly. Added `@PreDestroy` for graceful channel shutdown.

---

**Phase 3: Clean Code Recommendations & Final Checks**

1.  **Configuration:** Ensure all service URLs, ports, RabbitMQ details, and proto paths are consistently managed via environment variables (`.env` files and `docker-compose.yml`). Avoid hardcoding.
2.  **Error Handling:**
    *   Be specific in `catch` blocks. Log errors clearly.
    *   In gRPC handlers (Go, Node.js), map internal errors to appropriate gRPC status codes (`codes.InvalidArgument`, `codes.NotFound`, `codes.FailedPrecondition`, `codes.Internal`, `codes.Unavailable`).
    *   In the API Gateway, handle `StatusRuntimeException` and translate gRPC status codes to meaningful HTTP status codes and user-friendly error messages.
3.  **Idempotency (RabbitMQ):** The current RabbitMQ consumer logic might re-process a message if the service crashes *after* performing the action (e.g., deducting balance) but *before* acknowledging the message. For critical operations like payment, consider:
    *   Designing operations to be idempotent (e.g., checking if an order with a specific ID derived from the message already exists before creating).
    *   Using a Dead Letter Queue (DLQ) in RabbitMQ to move messages that fail repeatedly, preventing infinite loops and allowing manual inspection.
4.  **Consistency:** While using different languages is fine, maintain consistent patterns for configuration, logging, and error handling across services.
5.  **API Gateway Role:** As mentioned before, the gateway ideally focuses on cross-cutting concerns. Having it make gRPC calls works but tightly couples it. For larger systems, consider alternatives if this becomes complex.
6.  **Resource Management:** Ensure gRPC channels (`ManagedChannel` in Java, client connections in Node/Go) and RabbitMQ connections/channels are properly closed on application shutdown (using `@PreDestroy`, `process.on('SIGTERM')`, Go's `signal.Notify`).
7.  **Concurrency (User Balance):** The Go `UpdateUserBalance` currently lacks explicit locking. In a real-world scenario with potential concurrent requests for the same user, you *must* implement a locking mechanism (e.g., database row-level locking, optimistic locking with version numbers, or a mutex in the service layer if storage is in-memory) to prevent race conditions where the balance is read and updated incorrectly by simultaneous requests.
8.  **Testing:** Add unit and integration tests for the new RabbitMQ consumption logic and the updated order creation flow.

---

By following these steps, you should have a system where microservices consume queued requests upon restart, and the order service correctly calculates totals and deducts user balances. Remember to restart all relevant services and potentially RabbitMQ after making these changes.