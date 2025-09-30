# iCompras - Microservices with Spring Boot and Kafka

This project implements a complete e-commerce microservices architecture using Spring Boot and Apache Kafka for event-driven communication between services.

## 🏗️ Architecture

The system consists of the following microservices:

- **📦 Pedidos (Orders)** - Manages order creation and processing
- **👥 Clientes (Customers)** - Customer management service
- **🛍️ Produtos (Products)** - Product catalog service
- **💰 Faturamento (Billing)** - Invoice generation and billing
- **🚚 Logística (Logistics)** - Order shipping and delivery
- **🔧 Serviços (Services)** - Shared infrastructure services

## 🚀 Technologies

- **Java 21**
- **Spring Boot 3.5.0**
- **Spring Kafka** - For message streaming
- **Spring Data JPA** - Data persistence
- **Spring Cloud OpenFeign** - Service communication
- **PostgreSQL** - Database
- **Docker & Docker Compose** - Containerization
- **Apache Kafka** - Message broker
- **MapStruct** - Object mapping
- **Lombok** - Code generation
- **JasperReports** - Report generation

## 📋 Prerequisites

- Java 21
- Maven 3.6+
- Docker and Docker Compose

## 🛠️ Setup and Installation

### 1. Start Infrastructure Services

Navigate to the infrastructure directory and start the required services:

```bash
# Start Kafka and Zookeeper
cd icompras-servicos/broker
docker-compose up -d

# Start PostgreSQL database
cd ../database
docker-compose up -d

# Start MinIO (S3-compatible storage)
cd ../bucket
docker-compose up -d
```

### 2. Run Microservices

Each microservice can be started independently:

```bash
# Clientes service
cd clientes
./mvnw spring-boot:run

# Produtos service
cd produtos
./mvnw spring-boot:run

# Pedidos service
cd pedidos
./mvnw spring-boot:run

# Faturamento service
cd faturamento
./mvnw spring-boot:run

# Logística service
cd logistica
./mvnw spring-boot:run
```

## 🔧 Configuration

### Kafka Topics

The application uses the following Kafka topics for inter-service communication:

- `icompras.pedidos-pagos` - Paid orders
- `icompras.faturamento` - Billing events
- `icompras.logistica` - Logistics updates

### Database Setup

Execute the SQL schema located at `icompras-servicos/database/schema.sql` to set up the database structure.

## 📊 Monitoring

- **Kafka UI**: Available at `http://localhost:8090` for monitoring Kafka topics and messages
- **PostgreSQL**: Available at `localhost:5432`
- **MinIO Console**: Available for file storage management

## 🔄 Event Flow

1. **Order Creation**: Customer creates an order through the Pedidos service
2. **Payment Processing**: Payment events are published to Kafka
3. **Billing**: Faturamento service generates invoices
4. **Logistics**: Logística service handles shipping coordination
5. **Status Updates**: All services communicate status changes via Kafka events

## 📁 Project Structure

```
curso-spring-kafka/
├── clientes/           # Customer management microservice
├── produtos/           # Product catalog microservice
├── pedidos/            # Order management microservice
├── faturamento/        # Billing and invoice microservice
├── logistica/          # Logistics and shipping microservice
├── icompras-servicos/  # Infrastructure and shared services
│   ├── broker/         # Kafka configuration
│   ├── database/       # PostgreSQL setup
│   └── bucket/         # MinIO storage setup
└── *.zip              # Service deployment packages
```

## 🤝 Contributing

This is a learning project for Spring Boot and Kafka integration. Feel free to explore the code and experiment with the microservices architecture.

## 📄 License

This project is for educational purposes as part of a Spring Boot and Kafka course.
