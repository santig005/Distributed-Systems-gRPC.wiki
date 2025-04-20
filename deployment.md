# Deploying Your Project to AWS

This guide provides a detailed step-by-step process for deploying your project to AWS, hosting the API Gateway, microservices, and RabbitMQ on separate EC2 instances.

**Assumptions:**

- You have an AWS account and are familiar with the AWS Management Console.
- You have basic knowledge of the Linux command-line interface.
- You have configured your AWS CLI with the necessary credentials.
- You have chosen an AWS Region where you want to deploy.
- You will be using Ubuntu Server 20.04 LTS (or a similar Linux distribution) for your EC2 instances. Adjust commands accordingly for other distributions.
- You will use Security Groups to control network traffic between your instances.

**High-Level Architecture:**

1. **API Gateway Instance:** Runs the Spring Boot API Gateway application.
2. **Microservices Instances:**
   - **Order Service Instance:** Runs the Node.js order service.
   - **Product Service Instance:** Runs the Node.js product service.
   - **User Service Instance:** Runs the Go user service (likely using gRPC).
3. **RabbitMQ Instance:** Hosts the RabbitMQ message broker.
4. **Security Groups:** Control network traffic.

---

## Step 1: Launching EC2 Instances

### 1.1. Launching the API Gateway Instance

- Navigate to EC2 in the AWS Management Console.
- Click "Launch Instance".
- **AMI:** Choose a suitable Linux AMI (e.g., Ubuntu Server 20.04 LTS).
- **Instance Type:** Select an appropriate instance type (e.g., `t2.medium`).
- **Configure Instance Details:**
  - **Network:** Choose your VPC.
  - **Subnet:** Choose a suitable subnet (public or private with NLB).
  - **Auto-assign Public IP:** Enable (for public subnet and direct access) or disable.
- **Add Storage:** Configure root volume size.
- **Configure Security Group:**
  - **Create a new security group:** `api-gateway-sg`.
  - **Inbound Rules:**
    - **Type:** HTTP, **Port Range:** 80, **Source:** 0.0.0.0/0
    - **Type:** HTTPS, **Port Range:** 443, **Source:** 0.0.0.0/0 (optional)
    - **Type:** SSH, **Port Range:** 22, **Source:** Your IP address range
  - **Outbound Rules:** Allow all initially.
- **Review and Launch:** Choose an existing key pair or create a new one. Download the `.pem` file.
- **Tag:** Name the instance `api-gateway-instance`.

### 1.2. Launching the Microservices Instances (Order, Product, User)

Repeat the launch process for each microservice:

- **AMI:** Same Linux AMI.
- **Instance Type:** Choose based on load (e.g., `t2.small`).
- **Configure Instance Details:**
  - **Network:** Same VPC.
  - **Subnet:** Private subnets recommended.
  - **Auto-assign Public IP:** Disable.
- **Add Storage:** Configure as needed.
- **Configure Security Group:**
  - `order-service-sg`: SSH (22 from your IP), Custom TCP (e.g., 3001) from `api-gateway-sg`.
  - `product-service-sg`: SSH (22 from your IP), Custom TCP (e.g., 3002) from `api-gateway-sg`.
  - `user-service-sg`: SSH (22 from your IP), Custom TCP (e.g., 50051) from `api-gateway-sg`.
  - Outbound: Allow all initially.
- **Review and Launch:** Use the same key pair.
- **Tag:** `order-service-instance`, `product-service-instance`, `user-service-instance`.

### 1.3. Launching the RabbitMQ Instance

- **AMI:** Same Linux AMI.
- **Instance Type:** Choose based on message volume (e.g., `t2.small`).
- **Configure Instance Details:**
  - **Network:** Same VPC.
  - **Subnet:** Private subnet recommended.
  - **Auto-assign Public IP:** Disable.
- **Add Storage:** Configure as needed.
- **Configure Security Group:**
  - `rabbitmq-sg`:
    - Inbound: SSH (22 from your IP).
    - Inbound: Custom TCP (5672 - AMQP) from all service SGs.
    - Inbound: HTTP (15672 - Management UI) from restricted sources.
  - Outbound: Allow all initially.
- **Review and Launch:** Use the same key pair.
- **Tag:** `rabbitmq-instance`.

---

## Step 2: Configuring the RabbitMQ Instance

```bash
chmod 400 <your-private-key.pem>
ssh -i <your-private-key.pem> ubuntu@<public-ip-rabbitmq>
```

```bash
sudo apt update
sudo apt install -y rabbitmq-server
sudo systemctl start rabbitmq-server
sudo systemctl enable rabbitmq-server
sudo systemctl status rabbitmq-server
```

Enable the management plugin:

```bash
sudo rabbitmq-plugins enable rabbitmq_management
```

Set up users (secure this!):

```bash
sudo rabbitmqctl add_user <your_username> <your_password>
sudo rabbitmqctl set_user_tags <your_username> administrator
sudo rabbitmqctl set_permissions -p / <your_username> ".*" ".*" ".*"
sudo rabbitmqctl delete_user guest
```

---

## Step 3: Configuring the Microservices Instances

### 3.1. Order Service

```bash
chmod 400 <your-private-key.pem>
ssh -i <your-private-key.pem> ubuntu@<public-ip-order-service>
```

Install Node.js:

```bash
sudo apt update
sudo apt install -y nodejs npm
```

Transfer and setup:

```bash
scp -r -i <your-private-key.pem> /path/to/your/project/microservices/order_service ubuntu@<public-ip-order-service>:/home/ubuntu/
cd /home/ubuntu/order_service
npm install
```

Create `.env`:

```bash
nano .env
```

```env
RABBITMQ_HOST=<private-ip-rabbitmq>
RABBITMQ_PORT=5672
```

Start service:

```bash
npm start
```

Using `pm2`:

```bash
sudo npm install -g pm2
pm2 start server.js --name "order-service"
pm2 startup systemd
pm2 save
```

### 3.2. Product Service

Same as Order Service. Replace `order_service` with `product_service`.

### 3.3. User Service (Go)

```bash
chmod 400 <your-private-key.pem>
ssh -i <your-private-key.pem> ubuntu@<public-ip-user-service>
```

```bash
sudo apt update
sudo apt install -y golang-go
```

Transfer and setup:

```bash
scp -r -i <your-private-key.pem> /path/to/your/project/microservices/user_service ubuntu@<public-ip-user-service>:/home/ubuntu/
cd /home/ubuntu/user_service
go mod tidy
```

Run service:

```bash
go build -o user-service .
nohup ./user-service &
```

---

## Step 4: Configuring the API Gateway Instance

```bash
chmod 400 <your-private-key.pem>
ssh -i <your-private-key.pem> ubuntu@<public-ip-api-gateway>
```

Install Java and Maven:

```bash
sudo apt update
sudo apt install -y openjdk-11-jdk maven
```

Transfer and build:

```bash
scp -r -i <your-private-key.pem> /path/to/your/project/api-gateway ubuntu@<public-ip-api-gateway>:/home/ubuntu/
cd /home/ubuntu/api-gateway
```

Configure `application.properties`:

```properties
server.port=8080
spring.rabbitmq.host=<private-ip-rabbitmq>
spring.rabbitmq.port=5672
spring.rabbitmq.username=your_rabbitmq_username
spring.rabbitmq.password=your_rabbitmq_password
```

Configure `GatewayConfig.java`:

```java
@Configuration
public class GatewayConfig {

    @Bean
    public OrderServiceClient orderServiceClient() {
        return new OrderServiceClient("<private-ip-order-service>:<grpc-port>");
    }

    @Bean
    public ProductServiceClient productServiceClient() {
        return new ProductServiceClient("<private-ip-product-service>:<grpc-port>");
    }

    @Bean
    public UserServiceClient userServiceClient() {
        return new UserServiceClient("<private-ip-user-service>:<grpc-port>");
    }
}
```

Build and run:

```bash
./mvnw clean install
java -jar target/api-gateway-0.0.1-SNAPSHOT.jar &
```

Or:

```bash
nohup java -jar target/api-gateway-0.0.1-SNAPSHOT.jar &
```

---

## Step 5: Inter-Service Communication and RabbitMQ

- Verify all IPs and ports are correct in `.env`, Java config, and Go code.
- Make sure RabbitMQ credentials match in each service.

---

## Step 6: Monitoring and Logging

- Use **CloudWatch** for EC2 and app logs.
- Use **RabbitMQ Management UI** to monitor queues.
- Implement app-level health checks.

---

## Step 7: Load Balancing and Auto Scaling (Optional)

- Use **NLB/ALB** for API Gateway.
- Use **ASGs** for scaling microservices.

---

## Important Considerations

- **Security:** Use security groups, VPC isolation, and encrypted credentials.
- **Automation:** Use tools like Ansible or CI/CD pipelines.
- **Observability:** Add structured logging and metrics.
- **Reliability:** Implement retries, circuit breakers, and health probes.

---
