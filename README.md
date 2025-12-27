# AgroSphere Backend Platform

## Product Overview

AgroSphere is a backend platform that powers a digital ecosystem for farmers, suppliers, and agricultural service providers.  
The product focuses on enabling informed decision-making, streamlined crop operations, and secure transactions through a modular, scalable backend system.

AgroSphere acts as a central system where farmers can manage crop-related activities, access insights, place orders, and interact with financial and logistics services through a single unified platform.

The platform is designed to support both web and mobile clients while remaining flexible enough to evolve into multiple agriculture-related products over time.

---

## What the Product Offers

AgroSphere provides a combination of operational tools and intelligence-driven insights to users in the agriculture domain.

### Core Capabilities
- Crop intelligence and recommendations
- Order and logistics management
- Financial tracking and transactions
- Secure user authentication and role-based access
- Scalable service architecture for future expansion

---

## Target Users

- **Farmers**
- **Suppliers / Vendors**
- **Logistics partners**
- **Platform administrators**

---

## User Stories

### Farmer User Stories

- A farmer can create an account and securely log in to the platform.
- A farmer can manage their profile and farm-related details.
- A farmer can view crop-specific insights such as growth recommendations, seasonal guidance, and productivity suggestions.
- A farmer can request crop analysis or recommendations based on farm data.
- A farmer can place orders for agricultural products or services.
- A farmer can track the status of placed orders and deliveries.
- A farmer can view past orders and transaction history.
- A farmer can make payments for services, products, or subscriptions.
- A farmer can access a digital wallet or balance summary.
- A farmer can receive system notifications related to orders, insights, or payments.

---

### Supplier / Vendor User Stories

- A supplier can register and access the platform.
- A supplier can list products or services related to agriculture.
- A supplier can receive and manage orders placed by farmers.
- A supplier can update order status and availability.
- A supplier can view financial records related to completed orders.

---

### Logistics Partner User Stories

- A logistics partner can view assigned deliveries.
- A logistics partner can update delivery progress.
- A logistics partner can mark orders as delivered or failed.
- A logistics partner can view delivery history.

---

### Administrator User Stories

- An administrator can manage users and roles.
- An administrator can monitor platform activity.
- An administrator can view system-level metrics and logs.
- An administrator can manage service configurations and permissions.

---

## Product Monetization Model

AgroSphere supports multiple monetization approaches:

- **Subscription-based access** to premium crop insights
- **Pay-per-use** for advanced crop analysis or recommendations
- **Transaction-based fees** on orders and logistics
- **Wallet-based payments** for platform services
- **Future integrations** with external payment providers

---

## Technology Stack

### Core Backend
- NestJS (API Gateway & Auth Service)
- Go (Orders & Logistics Service)
- Python (Crop Intelligence Service)
- Laravel (Finance Service)

### Databases
- PostgreSQL (Primary shared database)
- PostgreSQL (Service-owned database for Orders)
- Redis (Caching, rate limiting, ephemeral data)

### Communication
- REST (HTTP)
- gRPC (internal, optional)
- Message Queue (RabbitMQ / NATS)

### Infrastructure
- Docker
- Docker Compose
- Linux-based containers

### Observability
- Prometheus (metrics)
- Grafana (dashboards)
- Loki (logs)

### Authentication
- JWT-based authentication
- Service-to-service tokens

---

## System Components

### API Gateway (NestJS)
- Central entry point for clients
- Request routing and validation
- Authentication enforcement
- Service orchestration
- Real-time communication support

---

### Authentication Service (NestJS)
- User authentication and authorization
- Role and permission management
- Token issuance and validation

---

### Crop Intelligence Service (Python)
- Crop-related insights and recommendations
- Data analysis and background processing
- Event-driven and request-based workflows

---

### Orders & Logistics Service (Go)
- Order lifecycle management
- Delivery and logistics workflows
- Inventory and fulfillment handling
- Service-owned data storage

---

### Finance Service (Laravel)
- Wallets and transaction tracking
- Payment simulations or sandbox processing
- Financial record management

---

## Data Architecture

### Shared Database
Used by:
- Authentication Service
- Finance Service
- API Gateway (read-only)

### Service-Owned Database
- Orders Service maintains its own database
- No direct database access from other services

---

## Inter-Service Communication

### Synchronous
- REST APIs
- Optional gRPC for internal service calls

### Asynchronous
- Message queue used for:
  - Order lifecycle events
  - Payment processing events
  - Crop analysis tasks
  - System notifications

---

## Observability Layer

- Centralized logging using Loki
- Metrics collection via Prometheus
- Visual dashboards in Grafana
- Real-time monitoring of services and infrastructure

---

## Deployment Architecture

- All services containerized using Docker
- Docker Compose for local development
- Persistent volumes for databases
- Cloud-ready for GCP or AWS deployment

---

## Repository Structure

# AgroSphere Backend Platform

## Product Overview

AgroSphere is a backend platform that powers a digital ecosystem for farmers, suppliers, and agricultural service providers.  
The product focuses on enabling informed decision-making, streamlined crop operations, and secure transactions through a modular, scalable backend system.

AgroSphere acts as a central system where farmers can manage crop-related activities, access insights, place orders, and interact with financial and logistics services through a single unified platform.

The platform is designed to support both web and mobile clients while remaining flexible enough to evolve into multiple agriculture-related products over time.

---

## What the Product Offers

AgroSphere provides a combination of operational tools and intelligence-driven insights to users in the agriculture domain.

### Core Capabilities
- Crop intelligence and recommendations
- Order and logistics management
- Financial tracking and transactions
- Secure user authentication and role-based access
- Scalable service architecture for future expansion

---

## Target Users

- **Farmers**
- **Suppliers / Vendors**
- **Logistics partners**
- **Platform administrators**

---

## User Stories

### Farmer User Stories

- A farmer can create an account and securely log in to the platform.
- A farmer can manage their profile and farm-related details.
- A farmer can view crop-specific insights such as growth recommendations, seasonal guidance, and productivity suggestions.
- A farmer can request crop analysis or recommendations based on farm data.
- A farmer can place orders for agricultural products or services.
- A farmer can track the status of placed orders and deliveries.
- A farmer can view past orders and transaction history.
- A farmer can make payments for services, products, or subscriptions.
- A farmer can access a digital wallet or balance summary.
- A farmer can receive system notifications related to orders, insights, or payments.

---

### Supplier / Vendor User Stories

- A supplier can register and access the platform.
- A supplier can list products or services related to agriculture.
- A supplier can receive and manage orders placed by farmers.
- A supplier can update order status and availability.
- A supplier can view financial records related to completed orders.

---

### Logistics Partner User Stories

- A logistics partner can view assigned deliveries.
- A logistics partner can update delivery progress.
- A logistics partner can mark orders as delivered or failed.
- A logistics partner can view delivery history.

---

### Administrator User Stories

- An administrator can manage users and roles.
- An administrator can monitor platform activity.
- An administrator can view system-level metrics and logs.
- An administrator can manage service configurations and permissions.

---

## Product Monetization Model

AgroSphere supports multiple monetization approaches:

- **Subscription-based access** to premium crop insights
- **Pay-per-use** for advanced crop analysis or recommendations
- **Transaction-based fees** on orders and logistics
- **Wallet-based payments** for platform services
- **Future integrations** with external payment providers

---

## Technology Stack

### Core Backend
- NestJS (API Gateway & Auth Service)
- Go (Orders & Logistics Service)
- Python (Crop Intelligence Service)
- Laravel (Finance Service)

### Databases
- PostgreSQL (Primary shared database)
- PostgreSQL (Service-owned database for Orders)
- Redis (Caching, rate limiting, ephemeral data)

### Communication
- REST (HTTP)
- gRPC (internal, optional)
- Message Queue (RabbitMQ / NATS)

### Infrastructure
- Docker
- Docker Compose
- Linux-based containers

### Observability
- Prometheus (metrics)
- Grafana (dashboards)
- Loki (logs)

### Authentication
- JWT-based authentication
- Service-to-service tokens

---

## System Components

### API Gateway (NestJS)
- Central entry point for clients
- Request routing and validation
- Authentication enforcement
- Service orchestration
- Real-time communication support

---

### Authentication Service (NestJS)
- User authentication and authorization
- Role and permission management
- Token issuance and validation

---

### Crop Intelligence Service (Python)
- Crop-related insights and recommendations
- Data analysis and background processing
- Event-driven and request-based workflows

---

### Orders & Logistics Service (Go)
- Order lifecycle management
- Delivery and logistics workflows
- Inventory and fulfillment handling
- Service-owned data storage

---

### Finance Service (Laravel)
- Wallets and transaction tracking
- Payment simulations or sandbox processing
- Financial record management

---

## Data Architecture

### Shared Database
Used by:
- Authentication Service
- Finance Service
- API Gateway (read-only)

### Service-Owned Database
- Orders Service maintains its own database
- No direct database access from other services

---

## Inter-Service Communication

### Synchronous
- REST APIs
- Optional gRPC for internal service calls

### Asynchronous
- Message queue used for:
  - Order lifecycle events
  - Payment processing events
  - Crop analysis tasks
  - System notifications

---

## Observability Layer

- Centralized logging using Loki
- Metrics collection via Prometheus
- Visual dashboards in Grafana
- Real-time monitoring of services and infrastructure

---

## Deployment Architecture

- All services containerized using Docker
- Docker Compose for local development
- Persistent volumes for databases
- Cloud-ready for GCP or AWS deployment

---

## Repository Structure

```text
backend/
├── api-gateway-nest/
├── auth-service-nest/
├── crop-service-python/
├── orders-service-go/
├── finance-service-laravel/
├── docker-compose.yml
├── infra/
│   ├── prometheus/
│   ├── grafana/
│   └── loki/
