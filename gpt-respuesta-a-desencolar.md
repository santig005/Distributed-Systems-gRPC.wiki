Okay, let's break down how to implement the logic for retrying queued requests when a microservice comes back online. The most logical place to manage this is within the **API Gateway**, as it's already handling the initial request, the failure detection (presumably), the queuing, and it possesses the clients to communicate with the microservices.

Here’s a step-by-step guide:

**Core Idea:**

1.  **Detect Failure & Queue:** When the API Gateway fails to reach a microservice (e.g., gRPC connection refused), instead of just failing, it serializes the request details and sends them to a dedicated RabbitMQ queue for that specific microservice. (You mentioned you are already doing this in `RabbitMQService.java`).
2.  **Health Checking:** The API Gateway needs a mechanism to know when a microservice becomes available again.
3.  **Trigger Consumption:** When a microservice is detected as "UP", the API Gateway starts consuming messages from that service's specific failure queue.
4.  **Process & Retry:** For each message consumed, the API Gateway deserializes the original request and attempts to send it to the microservice using its gRPC client.
5.  **Acknowledge/Nack:** If the retry is successful, acknowledge the message in RabbitMQ. If it fails *again*, negatively acknowledge (Nack) it, potentially requeuing it or sending it to a Dead Letter Queue (DLQ) after several attempts.
6.  **Stop Consumption on Failure:** If the health check later detects the service is DOWN again, stop consuming from the queue to avoid unnecessary attempts.

---

**Step-by-Step Implementation:**

**Phase 1: Enhance Queuing (If Needed)**

*   **File:** `api-gateway/src/main/java/com/eafit/api_gateway/mom/RabbitMQService.java`
*   **File:** Potentially the gRPC Client classes (`OrderServiceClient.java`, `ProductServiceClient.java`, `UserServiceClient.java`) where the failures are caught.

*   **Action:**
    1.  **Ensure Comprehensive Data:** When you queue a failed request in `RabbitMQService.java`, make sure you are storing *all* necessary information to reconstruct and retry the original gRPC call. This typically includes:
        *   The target gRPC service and method name (e.g., "UserService/GetUser").
        *   The serialized request payload (e.g., the bytes or JSON representation of the gRPC request message).
        *   Any relevant metadata or headers if needed.
    2.  **Define Queue Names:** Ensure you have distinct queue names for each microservice's failed requests (e.g., `order-service-failure-queue`, `product-service-failure-queue`, `user-service-failure-queue`). These should be configurable, likely in `application.yml`.

**Phase 2: Implement Health Checking**

*   **File:** Create a new package/service, e.g., `api-gateway/src/main/java/com/eafit/api_gateway/health/`
*   **Files to Create:**
    *   `ServiceHealthChecker.java` (Interface or Abstract Class)
    *   `GrpcHealthChecker.java` (Implementation, possibly using gRPC Health Checking Protocol or simple pings)
    *   `ServiceRegistryHealthChecker.java` (Alternative implementation if using Eureka, Consul, etc.)
    *   `HealthCheckService.java` (Manages checkers and notifies listeners about status changes)
*   **Action:**
    1.  **Choose Strategy:** Decide how to detect service availability:
        *   **gRPC Health Checking Protocol:** Recommended standard. Microservices need to implement the health check endpoint.
        *   **Periodic Ping:** API Gateway periodically tries to connect/call a simple method on each gRPC service.
        *   **Service Registry:** If using Eureka, Consul, etc., leverage the registry's status information (requires Spring Cloud Discovery Client dependencies).
    2.  **Implement Checker:** Create the logic to perform the chosen health check periodically for each configured microservice.
    3.  **Status Management:** Maintain the current status (UP/DOWN) for each service.
    4.  **Event Notification:** Implement a mechanism (e.g., Spring Application Events, Observer pattern) within `HealthCheckService.java` to notify other components (like the queue consumers) when a service's status changes from DOWN to UP or UP to DOWN.

**Phase 3: Implement RabbitMQ Consumers for Retries**

*   **File:** Create new classes within `api-gateway/src/main/java/com/eafit/api_gateway/mom/`
*   **Files to Create:**
    *   `OrderRetryConsumer.java`
    *   `ProductRetryConsumer.java`
    *   `UserRetryConsumer.java`
*   **Action:**
    1.  **Configure Listeners:** Use Spring AMQP's `@RabbitListener` annotation (or manually configure `SimpleMessageListenerContainer` beans) for each failure queue (`order-service-failure-queue`, etc.).
        ```java
        // Example for OrderRetryConsumer.java
        package com.eafit.api_gateway.mom;

        import com.eafit.api_gateway.grpc.OrderServiceClient;
        import com.rabbitmq.client.Channel;
        import org.slf4j.Logger;
        import org.slf4j.LoggerFactory;
        import org.springframework.amqp.rabbit.annotation.RabbitListener;
        import org.springframework.amqp.support.AmqpHeaders;
        import org.springframework.beans.factory.annotation.Autowired;
        import org.springframework.messaging.handler.annotation.Header;
        import org.springframework.stereotype.Component;
        import java.io.IOException;
        // Assuming you have a way to deserialize the message back into your request object
        import com.eafit.api_gateway.dto.QueuedOrderRequest; // Example DTO

        @Component
        public class OrderRetryConsumer {

            private static final Logger log = LoggerFactory.getLogger(OrderRetryConsumer.class);
            private final OrderServiceClient orderServiceClient;
            // Inject other necessary components like a deserializer

            @Autowired
            public OrderRetryConsumer(OrderServiceClient orderServiceClient) {
                this.orderServiceClient = orderServiceClient;
            }

            // *** IMPORTANT: The listener needs to be programmatically started/stopped ***
            // *** Don't rely solely on @RabbitListener auto-startup for this use case ***
            // *** See Phase 4 for managing the listener lifecycle ***

            // This method will be invoked when the listener container is running
            public void processFailedOrderRequest(QueuedOrderRequest queuedRequest, Channel channel, @Header(AmqpHeaders.DELIVERY_TAG) long tag) throws IOException {
                log.info("Retrying order request from queue: {}", queuedRequest.getRequestId()); // Assuming request has an ID

                try {
                    // 1. Deserialize the message content (queuedRequest might already be deserialized by Spring AMQP)
                    // Example: Reconstruct the actual gRPC Order request object
                    com.eafit.order.Order grpcOrderRequest = convertToGrpcOrder(queuedRequest); // Implement this conversion

                    // 2. Call the actual gRPC service client
                    // Assuming your client method takes the gRPC request object
                    // You might need different methods in your client or inspect the queued message
                    // to know *which* original gRPC method to call (e.g., createOrder, getOrder)
                    orderServiceClient.createOrder(grpcOrderRequest); // Example call

                    // 3. Success: Acknowledge the message
                    log.info("Successfully retried order request: {}", queuedRequest.getRequestId());
                    channel.basicAck(tag, false); // Mark message as processed

                } catch (Exception e) {
                    log.error("Retry failed for order request {}: {}", queuedRequest.getRequestId(), e.getMessage());
                    // 4. Failure: Negative Acknowledgment
                    // Decide whether to requeue or send to DLQ (Dead Letter Queue)
                    // For simplicity here, we Nack without requeueing (assuming DLQ is configured)
                    // To requeue: channel.basicNack(tag, false, true); (Use with caution to avoid infinite loops)
                    channel.basicNack(tag, false, false); // false = don't requeue
                }
            }

            private com.eafit.order.Order convertToGrpcOrder(QueuedOrderRequest queuedRequest) {
                // Implement the logic to convert your queued data back to the specific gRPC request object
                // This depends heavily on how you serialized it in RabbitMQService.java
                // Example: If you stored JSON, deserialize JSON to the gRPC builder
                throw new UnsupportedOperationException("Implement conversion logic");
            }
        }
        ```
    2.  **Implement Logic:** Inside the listener method:
        *   Deserialize the message body to get the original request details.
        *   Use the appropriate gRPC client (`OrderServiceClient`, `ProductServiceClient`, `UserServiceClient`) injected into the consumer component.
        *   Call the correct gRPC method with the reconstructed request.
        *   Handle success (`channel.basicAck`).
        *   Handle errors (`channel.basicNack`). Implement retry limits and DLQ logic here or via RabbitMQ queue policies.

**Phase 4: Manage Listener Lifecycle based on Health**

*   **File:** `api-gateway/src/main/java/com/eafit/api_gateway/config/RabbitMQConfig.java` (or a new config class)
*   **File:** `api-gateway/src/main/java/com/eafit/api_gateway/health/HealthCheckService.java` (from Phase 2)
*   **File:** A new service, e.g., `api-gateway/src/main/java/com/eafit/api_gateway/mom/QueueLifecycleManager.java`

*   **Action:**
    1.  **Configure Containers Manually:** Instead of relying only on `@RabbitListener` auto-startup, define `SimpleMessageListenerContainer` beans programmatically in a configuration class. This gives you control objects to start/stop.
        ```java
        // Example in RabbitMQConfig.java
        @Configuration
        public class RabbitMQConfig {

            public static final String ORDER_FAILURE_QUEUE = "order-service-failure-queue"; // Get from properties
            public static final String ORDER_LISTENER_ID = "orderRetryListenerContainer";

            @Bean
            public SimpleMessageListenerContainer orderRetryListenerContainer(ConnectionFactory connectionFactory, OrderRetryConsumer orderRetryConsumer) {
                SimpleMessageListenerContainer container = new SimpleMessageListenerContainer();
                container.setConnectionFactory(connectionFactory);
                container.setQueueNames(ORDER_FAILURE_QUEUE);
                // Set up the message listener adapter to call your consumer method
                MessageListenerAdapter adapter = new MessageListenerAdapter(orderRetryConsumer, "processFailedOrderRequest");
                container.setMessageListener(adapter);
                container.setAcknowledgeMode(AcknowledgeMode.MANUAL); // Use manual ack
                container.setConsumerTagStrategy(q -> ORDER_LISTENER_ID + "_" + q); // Optional: custom consumer tag
                container.setBeanName(ORDER_LISTENER_ID);
                container.setAutoStartup(false); // *** DO NOT START AUTOMATICALLY ***
                return container;
            }

            // ... Beans for Product and User queues/listeners ...
        }
        ```
    2.  **Create Lifecycle Manager:** Create `QueueLifecycleManager.java`. This service will listen for health status change events.
        ```java
        // Example in QueueLifecycleManager.java
        @Component
        public class QueueLifecycleManager {

            private static final Logger log = LoggerFactory.getLogger(QueueLifecycleManager.class);
            private final RabbitListenerEndpointRegistry registry; // Used to get containers by ID

            @Autowired
            public QueueLifecycleManager(RabbitListenerEndpointRegistry registry) {
                this.registry = registry;
            }

            // Listen for custom health events (implement ApplicationListener<YourHealthEvent>)
            // Or inject HealthCheckService and periodically check status if not event-driven
            @EventListener
            public void handleServiceHealthEvent(ServiceHealthEvent event) { // Assuming you create such an event
                log.info("Received health event: Service '{}' is {}", event.getServiceName(), event.getStatus());
                String listenerContainerId = getListenerIdForService(event.getServiceName()); // Map service name to listener ID
                if (listenerContainerId == null) return;

                MessageListenerContainer container = registry.getListenerContainer(listenerContainerId);

                if (container instanceof SimpleMessageListenerContainer) {
                    SimpleMessageListenerContainer simpleContainer = (SimpleMessageListenerContainer) container;
                    if (event.getStatus() == ServiceStatus.UP && !simpleContainer.isRunning()) {
                        log.info("Starting listener container: {}", listenerContainerId);
                        simpleContainer.start();
                    } else if (event.getStatus() == ServiceStatus.DOWN && simpleContainer.isRunning()) {
                        log.info("Stopping listener container: {}", listenerContainerId);
                        simpleContainer.stop();
                    }
                }
            }

            private String getListenerIdForService(String serviceName) {
                // Map your service names (e.g., "order-service") to the container bean names/IDs
                if ("order-service".equalsIgnoreCase(serviceName)) {
                    return RabbitMQConfig.ORDER_LISTENER_ID;
                }
                // Add mappings for product, user, etc.
                return null;
            }

            // Enum for status used in the event
            public enum ServiceStatus { UP, DOWN }

            // Example Event class (create this)
            public static class ServiceHealthEvent /* extends ApplicationEvent */ { // Make it a Spring event if desired
                private final String serviceName;
                private final ServiceStatus status;
                // constructor, getters
                 public ServiceHealthEvent(String serviceName, ServiceStatus status) {
                     // super(source); // If extending ApplicationEvent
                     this.serviceName = serviceName;
                     this.status = status;
                 }
                 public String getServiceName() { return serviceName; }
                 public ServiceStatus getStatus() { return status; }
            }
        }

        ```
    3.  **Integrate Health and Lifecycle:**
        *   Inject the `RabbitListenerEndpointRegistry` into your `QueueLifecycleManager`.
        *   When the `HealthCheckService` detects a service is UP, the `QueueLifecycleManager` gets the corresponding `MessageListenerContainer` using its ID (e.g., `orderRetryListenerContainer`) from the registry and calls `start()` on it.
        *   When the `HealthCheckService` detects a service is DOWN, the `QueueLifecycleManager` gets the container and calls `stop()` on it.

**Phase 5: Configuration**

*   **File:** `api-gateway/src/main/resources/application.yml` (or `.properties`)
*   **Action:**
    1.  **Define Queue Names:**
        ```yaml
        rabbitmq:
          queues:
            order-failure: order-service-failure-queue
            product-failure: product-service-failure-queue
            user-failure: user-service-failure-queue
          # Potentially configure DLX (Dead Letter Exchange) and DLQ names here too
          # dlx-name: retry-dlx
          # order-dlq: order-service-dlq
        ```
    2.  **Configure Health Checks:** Add properties for service URLs/names needed by your `HealthCheckService`.
        ```yaml
        healthcheck:
          services:
            order:
              address: "dns:///order-service:50051" # Example gRPC address
              name: "order-service"
            product:
              address: "dns:///product-service:50052"
              name: "product-service"
            user:
              address: "dns:///user-service:50053"
              name: "user-service"
          check-interval-ms: 10000 # Check every 10 seconds
        ```
    3.  **Configure RabbitMQ Connection:** Ensure your standard RabbitMQ connection details are present.

---

**Summary of Changes:**

1.  **`api-gateway/mom/RabbitMQService.java`**: Ensure full request context is queued.
2.  **`api-gateway/grpc/*ServiceClient.java`**: Modify error handling to call `RabbitMQService` on failure.
3.  **`api-gateway/health/` (New Package)**: Implement `HealthCheckService` and specific checkers.
4.  **`api-gateway/mom/*RetryConsumer.java` (New Classes)**: Implement RabbitMQ listeners to process messages from failure queues, call gRPC clients, and handle Ack/Nack.
5.  **`api-gateway/config/RabbitMQConfig.java`**: Define `SimpleMessageListenerContainer` beans programmatically with `autoStartup=false`.
6.  **`api-gateway/mom/QueueLifecycleManager.java` (New Class)**: Listen for health status changes and call `start()`/`stop()` on the listener containers via `RabbitListenerEndpointRegistry`.
7.  **`api-gateway/resources/application.yml`**: Add configuration for queue names, health check targets, and intervals.

This approach centralizes the retry logic in the API Gateway, leveraging its existing knowledge of RabbitMQ and the gRPC clients, and reacts dynamically to the availability of the downstream microservices. Remember to handle potential errors during the retry process carefully (e.g., using Dead Letter Queues).