Okay, here's the detailed step-by-step guide for deploying your project to AWS in Markdown format:

# Deploying Your Project to AWS

This guide provides a detailed step-by-step process for deploying your project to AWS, hosting the API Gateway, microservices, and RabbitMQ on separate EC2 instances.

**Assumptions:**

*   You have an AWS account and are familiar with the AWS Management Console.
*   You have basic knowledge of the Linux command-line interface.
*   You have configured your AWS CLI with the necessary credentials.
*   You have chosen an AWS Region where you want to deploy.
*   You will be using Ubuntu Server 20.04 LTS (or a similar Linux distribution) for your EC2 instances. Adjust commands accordingly for other distributions.
*   You will use Security Groups to control network traffic between your instances.

**High-Level Architecture:**

1.  **API Gateway Instance:** Runs the Spring Boot API Gateway application.
2.  **Microservices Instances:**
    *   **Order Service Instance:** Runs the Node.js order service.
    *   **Product Service Instance:** Runs the Node.js product service.
    *   **User Service Instance:** Runs the Go user service (likely using gRPC).
3.  **RabbitMQ Instance:** Hosts the RabbitMQ message broker.
4.  **Security Groups:** Control network traffic.

## Step 1: Launching EC2 Instances

### 1.1. Launching the API Gateway Instance:

*   Navigate to EC2 in the AWS Management Console.
*   Click "Launch Instance".
*   **AMI:** Choose a suitable Linux AMI (e.g., Ubuntu Server 20.04 LTS).
*   **Instance Type:** Select an appropriate instance type (e.g., `t2.medium`).
*   **Configure Instance Details:**
    *   **Network:** Choose your VPC.
    *   **Subnet:** Choose a suitable subnet (public or private with NLB).
    *   **Auto-assign Public IP:** Enable (for public subnet and direct access) or disable.
*   **Add Storage:** Configure root volume size.
*   **Configure Security Group:**
    *   **Create a new security group:** `api-gateway-sg`.
    *   **Inbound Rules:**
        *   **Type:** HTTP, **Port Range:** 80, **Source:** 0.0.0.0/0
        *   **Type:** HTTPS, **Port Range:** 443, **Source:** 0.0.0.0/0 (optional)
        *   **Type:** SSH, **Port Range:** 22, **Source:** Your IP address range
    *   **Outbound Rules:** Allow all initially.
*   **Review and Launch:** Choose an existing key pair or create a new one. Download the `.pem` file.
*   **Tag:** Name the instance `api-gateway-instance`.

### 1.2. Launching the Microservices Instances (Order, Product, User):

Repeat the launch process for each microservice:

*   **AMI:** Same Linux AMI.
*   **Instance Type:** Choose based on load (e.g., `t2.small`).
*   **Configure Instance Details:**
    *   **Network:** Same VPC.
    *   **Subnet:** Private subnets recommended.
    *   **Auto-assign Public IP:** Disable.
*   **Add Storage:** Configure as needed.
*   **Configure Security Group:**
    *   **`order-service-sg`:**
        *   **Inbound:** SSH (22 from your IP), Custom TCP (e.g., 3001) from `api-gateway-sg`.
    *   **`product-service-sg`:**
        *   **Inbound:** SSH (22 from your IP), Custom TCP (e.g., 3002) from `api-gateway-sg`.
    *   **`user-service-sg`:**
        *   **Inbound:** SSH (22 from your IP), Custom TCP (e.g., 50051) from `api-gateway-sg`.
    *   **Outbound:** Allow all initially.
*   **Review and Launch:** Use the same key pair.
*   **Tag:** `order-service-instance`, `product-service-instance`, `user-service-instance`.

### 1.3. Launching the RabbitMQ Instance:

*   **AMI:** Same Linux AMI.
*   **Instance Type:** Choose based on message volume (e.g., `t2.small`).
*   **Configure Instance Details:**
    *   **Network:** Same VPC.
    *   **Subnet:** Private subnet recommended.
    *   **Auto-assign Public IP:** Disable.
*   **Add Storage:** Configure as needed.
*   **Configure Security Group:**
    *   **`rabbitmq-sg`:**
        *   **Inbound:** SSH (22 from your IP).
        *   **Inbound:** Custom TCP (5672 - AMQP) from `api-gateway-sg`, `order-service-sg`, `product-service-sg`, `user-service-sg`.
        *   **Inbound:** HTTP (15672 - Management UI) from restricted sources.
    *   **Outbound:** Allow all initially.
*   **Review and Launch:** Use the same key pair.
*   **Tag:** `rabbitmq-instance`.

## Step 2: Configuring the RabbitMQ Instance

1.  **SSH into the RabbitMQ instance:**

    \`\`\`bash
    chmod 400 <your-private-key.pem>
    ssh -i <your-private-key.pem> ubuntu@<public-ip-rabbitmq>
    \`\`\`

2.  **Update package lists:**

    \`\`\`bash
    sudo apt update
    \`\`\`

3.  **Install RabbitMQ:**

    \`\`\`bash
    sudo apt install -y rabbitmq-server
    \`\`\`

4.  **Start and enable RabbitMQ service:**

    \`\`\`bash
    sudo systemctl start rabbitmq-server
    sudo systemctl enable rabbitmq-server
    sudo systemctl status rabbitmq-server
    \`\`\`

5.  **Enable the RabbitMQ Management UI (optional):**

    \`\`\`bash
    sudo rabbitmq-plugins enable rabbitmq_management
    \`\`\`

6.  **Access the RabbitMQ Management UI:** `http://<public-ip-rabbitmq>:15672` (default: `guest/guest` - **change this!**).

    \`\`\`bash
    sudo rabbitmqctl add_user <your_username> <your_password>
    sudo rabbitmqctl set_user_tags <your_username> administrator
    sudo rabbitmqctl set_permissions -p / <your_username> ".*" ".*" ".*"
    sudo rabbitmqctl delete_user guest
    \`\`\`

7.  **Note the private IP address of the RabbitMQ instance.**

## Step 3: Configuring the Microservices Instances

### 3.1. Order Service Instance:

1.  **SSH into the Order Service instance:**

    \`\`\`bash
    chmod 400 <your-private-key.pem>
    ssh -i <your-private-key.pem> ubuntu@<public-ip-order-service>
    \`\`\`

2.  **Install Node.js and npm:**

    \`\`\`bash
    sudo apt update
    sudo apt install -y nodejs npm
    \`\`\`

3.  **Transfer the `microservices/order_service` directory:**

    \`\`\`bash
    scp -r -i <your-private-key.pem> /path/to/your/project/microservices/order_service ubuntu@<public-ip-order-service>:/home/ubuntu/
    \`\`\`

4.  **Install dependencies:**

    \`\`\`bash
    cd /home/ubuntu/order_service
    npm install
    \`\`\`

5.  **Configure environment variables (`.env`):**

    \`\`\`bash
    nano .env
    \`\`\`

    \`\`\`env
    RABBITMQ_HOST=<private-ip-rabbitmq>
    RABBITMQ_PORT=5672
    # Other environment variables
    \`\`\`

6.  **Run the Order Service:**

    \`\`\`bash
    npm start
    \`\`\`

    Using `pm2` (recommended):

    \`\`\`bash
    sudo npm install -g pm2
    pm2 start server.js --name "order-service"
    pm2 startup systemd
    # Follow pm2 startup instructions
    pm2 save
    \`\`\`

7.  **Note the private IP address.**

### 3.2. Product Service Instance:

Repeat steps from 3.1, replacing `order_service` with `product_service` and adjusting the port and process name.

### 3.3. User Service Instance:

1.  **SSH into the User Service instance:**

    \`\`\`bash
    chmod 400 <your-private-key.pem>
    ssh -i <your-private-key.pem> ubuntu@<public-ip-user-service>
    \`\`\`

2.  **Install Go:**

    \`\`\`bash
    sudo apt update
    sudo apt install -y golang-go
    \`\`\`

3.  **Transfer the `microservices/user_service` directory:**

    \`\`\`bash
    scp -r -i <your-private-key.pem> /path/to/your/project/microservices/user_service ubuntu@<public-ip-user-service>:/home/ubuntu/
    \`\`\`

4.  **Navigate to the project directory:**

    \`\`\`bash
    cd /home/ubuntu/user_service
    \`\`\`

5.  **Install dependencies (Go modules):**

    \`\`\`bash
    go mod tidy
    \`\`\`

6.  **Configure gRPC server address and RabbitMQ details in your Go code.**

7.  **Build and run the User Service:**

    \`\`\`bash
    go build -o user-service .
    nohup ./user-service &
    \`\`\`

    Using `systemd` or `supervisor` is recommended.

8.  **Note the private IP address.**

## Step 4: Configuring the API Gateway Instance

1.  **SSH into the API Gateway instance:**

    \`\`\`bash
    chmod 400 <your-private-key.pem>
    ssh -i <your-private-key.pem> ubuntu@<public-ip-api-gateway>
    \`\`\`

2.  **Install Java and Maven:**

    \`\`\`bash
    sudo apt update
    sudo apt install -y openjdk-11-jdk maven
    \`\`\`

3.  **Transfer the `api-gateway` directory:**

    \`\`\`bash
    scp -r -i <your-private-key.pem> /path/to/your/project/api-gateway ubuntu@<public-ip-api-gateway>:/home/ubuntu/
    \`\`\`

4.  **Navigate to the project directory:**

    \`\`\`bash
    cd /home/ubuntu/api-gateway
    \`\`\`

5.  **Configure `src/main/resources/application.properties` (or `application.yml`):**

    \`\`\`properties
    server.port=8080
    spring.rabbitmq.host=<private-ip-rabbitmq>
    spring.rabbitmq.port=5672
    spring.rabbitmq.username=your_rabbitmq_username
    spring.rabbitmq.password=your_rabbitmq_password
    # Other Spring Boot properties
    \`\`\`

    Configure microservice addresses in your Java configuration (e.g., `GatewayConfig.java`):

    \`\`\`java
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
    \`\`\`

    Replace placeholders with actual private IPs and gRPC ports.

6.  **Build the API Gateway application:**

    \`\`\`bash
    ./mvnw clean install
    \`\`\`

7.  **Run the API Gateway application:**

    \`\`\`bash
    java -jar target/api-gateway-0.0.1-SNAPSHOT.jar &
    \`\`\`

    Using `nohup` or `systemd` (recommended):

    \`\`\`bash
    nohup java -jar target/api-gateway-0.0.1-SNAPSHOT.jar &
    \`\`\`

8.  **Test the API Gateway** via its public IP address (or Load Balancer).

## Step 5: Inter-Service Communication and RabbitMQ Configuration

*   **API Gateway to Microservices:** Verify gRPC configurations in the API Gateway.
*   **Microservices and RabbitMQ:** Ensure RabbitMQ host, port, and credentials are correct in all services. Match queue and exchange names.

## Step 6: Monitoring and Logging

*   **AWS CloudWatch:** Monitor EC2 instances and application logs.
*   **RabbitMQ Management UI:** Monitor RabbitMQ.
*   **Application-Level Monitoring:** Implement health checks.

## Step 7: Load Balancing and Auto Scaling (Optional)

*   **API Gateway:** Use NLB or ALB for high availability and traffic distribution.
*   **Microservices:** Consider Auto Scaling Groups (ASGs) for scalability and availability.

## Important Considerations:

*   **Security:** Security Groups, IAM Roles, Network Isolation, TLS/SSL.
*   **Configuration Management:** Ansible, Chef, Puppet.
*   **Service Discovery:** Consul, AWS Cloud Map.
*   **Deployment Automation:** CI/CD pipelines (AWS CodePipeline, Jenkins).
*   **Error Handling and Retries.**
*   **Logging.**

Remember to adapt this guide to your specific project details and security requirements.