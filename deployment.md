Okay, let's break down the deployment of your project to AWS, hosting the API Gateway, microservices, and RabbitMQ on separate EC2 instances. This will be a detailed, step-by-step guide with commands.

**Assumptions:**

*   You have an AWS account and are familiar with the AWS Management Console.
*   You have basic knowledge of Linux command-line interface.
*   You have configured your AWS CLI with the necessary credentials.
*   You have chosen an AWS Region where you want to deploy.
*   You will be using Ubuntu Server 20.04 LTS (or a similar Linux distribution) for your EC2 instances. Adjust commands accordingly for other distributions.
*   You will use Security Groups to control network traffic between your instances.

**High-Level Architecture:**

1.  **API Gateway Instance:** Will run your Spring Boot API Gateway application. It will expose public endpoints and route requests to the appropriate microservices.
2.  **Microservices Instances:**
    *   **Order Service Instance:** Will run your Node.js order service.
    *   **Product Service Instance:** Will run your Node.js product service.
    *   **User Service Instance:** Will run your Go user service (likely using gRPC).
3.  **RabbitMQ Instance:** Will host your RabbitMQ message broker.
4.  **Security Groups:** You'll create security groups to allow necessary inbound and outbound traffic for each instance.

**Step 1: Launching EC2 Instances**

You'll need to launch four EC2 instances: one for the API Gateway, one for each microservice, and one for RabbitMQ.

**1.1. Launching the API Gateway Instance:**

*   Go to the AWS Management Console and navigate to EC2.
*   Click "Launch Instance".
*   **AMI (Amazon Machine Image):** Choose a suitable Linux AMI (e.g., Ubuntu Server 20.04 LTS).
*   **Instance Type:** Select an appropriate instance type based on your expected load (e.g., `t2.medium`).
*   **Configure Instance Details:**
    *   **Network:** Choose the VPC where you want to deploy.
    *   **Subnet:** Choose an appropriate subnet (ideally a public subnet if you want the API Gateway to be directly accessible, or a private subnet with a Network Load Balancer in front).
    *   **Auto-assign Public IP:** Enable (if in a public subnet and direct access is desired) or disable (if using a Load Balancer).
    *   Keep other settings as default or adjust as needed.
*   **Add Storage:** Configure the root volume size as required.
*   **Configure Security Group:**
    *   **Create a new security group:** Name it something like `api-gateway-sg`.
    *   **Inbound Rules:**
        *   **Type:** HTTP, **Port Range:** 80, **Source:** 0.0.0.0/0 (Allow public HTTP access).
        *   **Type:** HTTPS, **Port Range:** 443, **Source:** 0.0.0.0/0 (Allow public HTTPS access if you plan to use TLS).
        *   **Type:** SSH, **Port Range:** 22, **Source:** Your IP address range (for secure access).
    *   **Outbound Rules:** Allow all outbound traffic initially. You can restrict this later if needed.
*   **Review and Launch:** Review your configuration and click "Launch".
*   **Key Pair:** Choose an existing key pair or create a new one. Download the private key file (`.pem`) and store it securely. You'll need this to SSH into the instance.
*   **Tag the instance:** Give it a meaningful name like `api-gateway-instance`.

**1.2. Launching the Microservices Instances (Order, Product, User):**

Repeat the instance launch process for each microservice:

*   **AMI:** Same Linux AMI as the API Gateway.
*   **Instance Type:** Choose based on the expected load for each service (e.g., `t2.small` or `t2.medium`).
*   **Configure Instance Details:**
    *   **Network:** Same VPC as the API Gateway.
    *   **Subnet:** Choose appropriate subnets (ideally private subnets for security).
    *   **Auto-assign Public IP:** Disable. Microservices should not typically be directly publicly accessible.
*   **Add Storage:** Configure as needed.
*   **Configure Security Group:**
    *   **Create a new security group for each service:**
        *   `order-service-sg`:
            *   **Inbound:** SSH (Port 22 from your IP), Custom TCP (Port for the order service - you'll define this later, e.g., 3001) from the `api-gateway-sg`.
        *   `product-service-sg`:
            *   **Inbound:** SSH (Port 22 from your IP), Custom TCP (Port for the product service - you'll define this later, e.g., 3002) from the `api-gateway-sg`.
        *   `user-service-sg`:
            *   **Inbound:** SSH (Port 22 from your IP), Custom TCP (Port for the gRPC user service - you'll define this later, e.g., 50051) from the `api-gateway-sg`.
    *   **Outbound:** Allow all outbound traffic initially.
*   **Review and Launch:** Use the same key pair.
*   **Tag the instances:** `order-service-instance`, `product-service-instance`, `user-service-instance`.

**1.3. Launching the RabbitMQ Instance:**

*   **AMI:** Same Linux AMI.
*   **Instance Type:** Choose based on expected message volume (e.g., `t2.small` or `t2.medium`).
*   **Configure Instance Details:**
    *   **Network:** Same VPC.
    *   **Subnet:** Choose an appropriate subnet (ideally a private subnet).
    *   **Auto-assign Public IP:** Disable.
*   **Add Storage:** Configure as needed.
*   **Configure Security Group:**
    *   **Create a new security group:** `rabbitmq-sg`.
    *   **Inbound Rules:**
        *   **Type:** SSH, **Port Range:** 22, **Source:** Your IP address range.
        *   **Type:** Custom TCP, **Port Range:** 5672 (AMQP protocol), **Source:** `api-gateway-sg` and the microservice security groups (`order-service-sg`, `product-service-sg`, `user-service-sg`).
        *   **Type:** HTTP, **Port Range:** 15672 (RabbitMQ Management UI - restrict source as needed for security).
    *   **Outbound Rules:** Allow all outbound traffic initially.
*   **Review and Launch:** Use the same key pair.
*   **Tag the instance:** `rabbitmq-instance`.

**Step 2: Configuring the RabbitMQ Instance**

1.  **SSH into the RabbitMQ instance:**
    Replace `<your-private-key.pem>` and `<public-ip-rabbitmq>` with your actual values.

    bash
    chmod 400 <your-private-key.pem>
    ssh -i <your-private-key.pem> ubuntu@<public-ip-rabbitmq>

2.  **Update the package lists:**

    bash
    sudo apt update

3.  **Install RabbitMQ:**

    bash
    sudo apt install -y rabbitmq-server

4.  **Start and enable RabbitMQ service:**

    bash
    sudo systemctl start rabbitmq-server
    sudo systemctl enable rabbitmq-server
    sudo systemctl status rabbitmq-server

5.  **(Optional) Enable the RabbitMQ Management UI:**

    bash
    sudo rabbitmq-plugins enable rabbitmq_management

6.  **Access the RabbitMQ Management UI:** Open your web browser and navigate to `http://<public-ip-rabbitmq>:15672`. The default credentials are `guest/guest`. **It's highly recommended to change these default credentials and create new users with appropriate permissions.**

    bash
    sudo rabbitmqctl add_user <your_username> <your_password>
    sudo rabbitmqctl set_user_tags <your_username> administrator
    sudo rabbitmqctl set_permissions -p / <your_username> ".*" ".*" ".*"
    sudo rabbitmqctl delete_user guest

7.  **Note the private IP address of the RabbitMQ instance.** You will need this to configure your microservices and API Gateway. You can find it in the AWS EC2 Management Console under the instance details.

**Step 3: Configuring the Microservices Instances**

You'll need to SSH into each microservice instance and configure them.

**3.1. Order Service Instance:**

1.  **SSH into the Order Service instance:**

    bash
    chmod 400 <your-private-key.pem>
    ssh -i <your-private-key.pem> ubuntu@<public-ip-order-service>

2.  **Install Node.js and npm:**

    bash
    sudo apt update
    sudo apt install -y nodejs npm

3.  **Navigate to your project directory:** You'll need to transfer your `microservices/order_service` directory to the instance. You can use `scp` for this:

    bash
    scp -r -i <your-private-key.pem> /path/to/your/project/microservices/order_service ubuntu@<public-ip-order-service>:/home/ubuntu/

4.  **Install dependencies:**

    bash
    cd /home/ubuntu/order_service
    npm install

5.  **Configure environment variables:** Edit the `.env` file:

    bash
    nano .env

    Add the RabbitMQ connection details, replacing `<private-ip-rabbitmq>` with the actual private IP:

    env
    RABBITMQ_HOST=<private-ip-rabbitmq>
    RABBITMQ_PORT=5672
    # Add any other environment variables your service needs

6.  **Run the Order Service:**

    bash
    npm start

    You might want to use a process manager like `pm2` to keep the service running in the background and automatically restart it on failures.

    bash
    sudo npm install -g pm2
    pm2 start server.js --name "order-service"
    pm2 startup systemd
    # Follow the instructions output by pm2 startup to configure systemd
    pm2 save

7.  **Note the private IP address of the Order Service instance.**

**3.2. Product Service Instance:**

Repeat the steps from 3.1 for the Product Service instance:

1.  **SSH into the Product Service instance.**
2.  **Install Node.js and npm.**
3.  **Transfer the `microservices/product_service` directory using `scp`.**
4.  **Install dependencies (`npm install`).**
5.  **Configure environment variables (`.env`) with the RabbitMQ connection details.**
6.  **Run the Product Service (e.g., `npm start` or using `pm2`).**
7.  **Note the private IP address.**

**3.3. User Service Instance:**

1.  **SSH into the User Service instance:**

    bash
    chmod 400 <your-private-key.pem>
    ssh -i <your-private-key.pem> ubuntu@<public-ip-user-service>

2.  **Install Go:**

    bash
    sudo apt update
    sudo apt install -y golang-go

    You might need to configure your `GOPATH` and `PATH` environment variables.

3.  **Transfer the `microservices/user_service` directory using `scp`.**

    bash
    scp -r -i <your-private-key.pem> /path/to/your/project/microservices/user_service ubuntu@<public-ip-user-service>:/home/ubuntu/

4.  **Navigate to the project directory:**

    bash
    cd /home/ubuntu/user_service

5.  **Install dependencies (if any, using Go modules):**

    bash
    go mod tidy

6.  **Configure the gRPC server address and RabbitMQ connection details in your Go code.** You'll likely need to modify the `main.go` or a configuration file. Ensure the RabbitMQ host is set to the private IP of the RabbitMQ instance.

7.  **Build and run the User Service:**

    bash
    go build -o user-service .
    nohup ./user-service &

    Alternatively, use a process manager like `systemd` or `supervisor` for better management.

8.  **Note the private IP address of the User Service instance.**

**Step 4: Configuring the API Gateway Instance**

1.  **SSH into the API Gateway instance:**

    bash
    chmod 400 <your-private-key.pem>
    ssh -i <your-private-key.pem> ubuntu@<public-ip-api-gateway>

2.  **Install Java and Maven:**

    bash
    sudo apt update
    sudo apt install -y openjdk-11-jdk maven

3.  **Transfer the `api-gateway` directory using `scp`.**

    bash
    scp -r -i <your-private-key.pem> /path/to/your/project/api-gateway ubuntu@<public-ip-api-gateway>:/home/ubuntu/

4.  **Navigate to the project directory:**

    bash
    cd /home/ubuntu/api-gateway

5.  **Configure `application.properties` or `application.yml`:**

    bash
    nano src/main/resources/application.properties  # Or application.yml

    You'll need to configure the following:

    *   **Server Port:** The port your API Gateway will listen on (e.g., 8080).
    *   **RabbitMQ Connection Details:** Replace `<private-ip-rabbitmq>` with the actual private IP.

        properties
        server.port=8080
        spring.rabbitmq.host=<private-ip-rabbitmq>
        spring.rabbitmq.port=5672
        spring.rabbitmq.username=your_rabbitmq_username
        spring.rabbitmq.password=your_rabbitmq_password

    *   **Microservice Addresses:** Configure how your API Gateway will communicate with your microservices. Based on your `api-gateway/src/main/java/com/eafit/api_gateway/grpc` directory, it seems you're using gRPC for communication. You'll need to know the private IP addresses and gRPC ports of your microservices.

        For example, in `GatewayConfig.java` or similar configuration:

        java
        @Configuration
        public class GatewayConfig {

            @Bean
            public OrderServiceClient orderServiceClient() {
                return new OrderServiceClient("<private-ip-order-service>:<order-service-grpc-port>");
            }

            @Bean
            public ProductServiceClient productServiceClient() {
                return new ProductServiceClient("<private-ip-product-service>:<product-service-grpc-port>");
            }

            @Bean
            public UserServiceClient userServiceClient() {
                return new UserServiceClient("<private-ip-user-service>:<user-service-grpc-port>");
            }
        }

        **Make sure to replace the placeholders with the actual private IPs and the gRPC server ports you configured in your microservices.**

    *   **(Optional) Gateway Routes:** If you are using Spring Cloud Gateway (as implied by `GatewayConfig.java`), you will have route definitions in your configuration. Ensure these routes are correctly pointing to your microservices.

6.  **Build the API Gateway application:**

    bash
    ./mvnw clean install

7.  **Run the API Gateway application:**

    bash
    java -jar target/api-gateway-0.0.1-SNAPSHOT.jar &

    Consider using `nohup` or a process manager like `systemd` for production deployments.

    bash
    nohup java -jar target/api-gateway-0.0.1-SNAPSHOT.jar &

8.  **Test the API Gateway:** Once the application is running, you should be able to access its public endpoints via the public IP address (or the Load Balancer's address if you configured one) of the API Gateway instance on the configured HTTP/HTTPS ports.

**Step 5: Inter-Service Communication and RabbitMQ Configuration**

*   **API Gateway to Microservices:** Your API Gateway is configured to communicate with your microservices (likely via gRPC as per your project structure). Ensure the hostnames/IP addresses and ports are correctly configured.
*   **Microservices and RabbitMQ:** Your Node.js microservices (Order and Product) and potentially the API Gateway (via `RabbitMQService.java`) will connect to the RabbitMQ instance using its private IP address and the configured credentials. Verify that the queue and exchange names in your services match your intended messaging patterns. The Go user service might also interact with RabbitMQ.

**Step 6: Monitoring and Logging**

*   **AWS CloudWatch:** Consider using AWS CloudWatch to monitor your EC2 instances (CPU utilization, memory, disk I/O, network traffic) and your applications' logs. You can configure your applications to send logs to CloudWatch Logs.
*   **RabbitMQ Management UI:** Use the RabbitMQ Management UI to monitor queues, exchanges, and connections.
*   **Application-Level Monitoring:** Implement health checks in your microservices and expose them via endpoints that the API Gateway or a monitoring service can check.

**Step 7: Load Balancing and Auto Scaling (Optional but Recommended for Production)**

*   **API Gateway:** For a production environment, it's highly recommended to put a Network Load Balancer (NLB) or an Application Load Balancer (ALB) in front of your API Gateway instances. This provides high availability and distributes traffic. You can then have multiple API Gateway instances behind the load balancer for scalability.
*   **Microservices:** Consider using Auto Scaling Groups (ASGs) for your microservice instances to automatically scale the number of instances based on demand and to ensure high availability. Place these instances behind an NLB if direct routing to specific instances is needed, or rely on service discovery if implemented.

**Important Considerations:**

*   **Security:**
    *   **Security Groups:** Ensure your security groups are configured with the principle of least privilege. Only allow necessary traffic.
    *   **IAM Roles:** Use IAM roles for your EC2 instances to grant them permissions to interact with other AWS services securely, instead of embedding access keys directly in your code.
    *   **Network Isolation:** Consider using private subnets for your microservices and RabbitMQ instances to limit their direct exposure to the internet. Use a NAT Gateway if they need outbound internet access.
    *   **TLS/SSL:** Implement TLS/SSL encryption for communication between the API Gateway and clients, and potentially between internal services.
*   **Configuration Management:** For more complex environments, consider using a configuration management tool like Ansible, Chef, or Puppet to automate the configuration of your instances.
*   **Service Discovery:** For larger microservices architectures, implementing service discovery (e.g., using Consul or AWS Cloud Map) can make it easier for services to find and communicate with each other dynamically.
*   **Deployment Automation:** Use CI/CD pipelines (e.g., AWS CodePipeline, Jenkins) to automate the build, test, and deployment process of your application updates.
*   **Error Handling and Retries:** Implement robust error handling and retry mechanisms in your API Gateway and microservices to handle transient failures.
*   **Logging:** Implement comprehensive logging in all your services for debugging and monitoring.