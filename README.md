# Real-Time Order Tracking System (Backend)

A robust, enterprise-ready backend application built with **Spring Boot 3**, **Java 17**, **Spring Security (JWT)**, **MySQL**, and **WebSockets / SSE** to deliver real-time order lifecycle tracking, product and inventory management, notification broadcasting, and business analytics.

---

## 🚀 Key Features

- **Authentication & Security**:
  - Stateless JWT-based authentication with Access and Refresh tokens.
  - Role-Based Access Control (`ROLE_USER`, `ROLE_ADMIN`).
  - Email OTP verification and secure password reset workflow.
  - BCrypt password encryption.

- **Real-Time Order Tracking & Management**:
  - Full order lifecycle: `PENDING` ➔ `PROCESSING` ➔ `SHIPPED` ➔ `DELIVERED` / `CANCELLED`.
  - Real-time updates delivered to clients via **WebSockets (STOMP / SockJS)** and **Server-Sent Events (SSE)**.
  - Multi-item orders with address mapping and automated invoice generation.

- **Product & Inventory Management**:
  - Categorized product catalog with low-stock tracking and threshold alerts.
  - Multipart image upload integration with Cloudinary.

- **Analytics & Dashboard Metrics**:
  - Revenue analytics (daily, weekly, 30-day, custom date ranges).
  - Sales volume, best-performing items, and visitor activity tracking.

- **API Documentation**:
  - Interactive OpenAPI / Swagger UI documentation.

---

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| **Framework** | Spring Boot 3.3.2 |
| **Language** | Java 17 |
| **Database** | MySQL 8.x with Spring Data JPA / Hibernate |
| **Security** | Spring Security 6 + JJWT 0.12.6 |
| **Real-time Communication** | Spring WebSocket (STOMP / SockJS) & SSE |
| **Cloud Storage** | Cloudinary |
| **Mail Service** | Spring Boot Mail (JavaMailSender / SMTP) |
| **API Docs** | SpringDoc OpenAPI (Swagger UI) 2.2.0 |
| **Build Tool** | Apache Maven Wrapper |

---

## 📋 Prerequisites

Before running the application, ensure you have:
- **Java Development Kit (JDK)**: Version 17 or higher
- **MySQL Server**: Version 8.0 or higher running locally or remotely
- **Git**

---

## ⚙️ Configuration & Setup

### 1. Database Setup
Create a MySQL database (the application will also attempt to auto-create it if permissions allow):
```sql
CREATE DATABASE `order-system`;
```

### 2. Configure `application.properties`
Review or update `src/main/resources/application.properties`:

```properties
spring.application.name=Real-Time-Order-Tracking-System
server.port=1111

# MySQL Database Configuration
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.datasource.url=jdbc:mysql://localhost:3306/order-system?createDatabaseIfNotExist=true
spring.datasource.username=root
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

# JWT Configuration
jwt.secret=your-secure-secret-key-1234567890abcdef1234567890abcdef
jwt.expiration=86400000
jwt.refresh.expiration=604800000

# Mail Configuration (SMTP)
spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username=your_email@gmail.com
spring.mail.password=your_app_password
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true
```

---

## 🏃 Running the Application

### Using the Maven Wrapper:

1. **Make the wrapper script executable (macOS/Linux)**:
   ```bash
   chmod +x mvnw
   ```

2. **Build and run**:
   ```bash
   ./mvnw spring-boot:run
   ```

3. The server starts on port `1111` by default:
   - Application URL: `http://localhost:1111`
   - Swagger UI: `http://localhost:1111/swagger-ui/index.html`
   - OpenAPI Docs: `http://localhost:1111/v3/api-docs`
   - WebSocket Endpoint: `http://localhost:1111/ws`

---

## 📡 API Overview

### 🔐 Authentication (`/api/auth`)
| Method | Endpoint | Description | Public? |
|---|---|---|---|
| `POST` | `/api/auth/register` | Register new user account & dispatch OTP | ✅ Yes |
| `POST` | `/api/auth/verify-otp` | Verify OTP for registration | ✅ Yes |
| `POST` | `/api/auth/login` | Authenticate user and receive JWT token | ✅ Yes |
| `GET` | `/api/auth/otp/{email}` | Request OTP for password reset | ✅ Yes |
| `POST` | `/api/auth/forgot/{email}/{password}` | Reset account password | ✅ Yes |

### 📦 Orders (`/api/orders`)
| Method | Endpoint | Description | Auth Required? |
|---|---|---|---|
| `POST` | `/api/orders` | Create a new order | 🔒 Yes |
| `POST` | `/api/orders/address` | Set/update delivery address for order | 🔒 Yes |
| `POST` | `/api/orders/{id}/{status}` | Update order status (triggers real-time update) | 🔒 Yes |
| `GET` | `/api/orders/{id}` | Get details of a specific order | 🔒 Yes |
| `GET` | `/api/orders` | Fetch all orders | 🔒 Yes |
| `GET` | `/api/orders/history/{userId}` | Order history for a specific user | 🔒 Yes |
| `GET` | `/api/orders/{orderId}/invoice` | Generate/download order invoice | 🔒 Yes |
| `GET` | `/api/orders/status/{status}` | Filter orders by status | 🔒 Yes |
| `GET` | `/api/orders/revenue/{type}` | Revenue breakdown by time range | 🔒 Yes |
| `GET` | `/api/orders/week` | Current week order analytics | 🔒 Yes |
| `GET` | `/api/orders/30/days` | Past 30 days order analytics | 🔒 Yes |

### 🏷️ Products (`/api/products`)
| Method | Endpoint | Description | Auth Required? |
|---|---|---|---|
| `GET` | `/api/products/all` | Retrieve all active products | ✅ Public |
| `GET` | `/api/products/{id}` | Retrieve product by ID | ✅ Public |
| `GET` | `/api/products/category` | Retrieve products by category | ✅ Public |
| `GET` | `/api/products/recent` | Recently added products | ✅ Public |
| `GET` | `/api/products/low/stock` | Query low stock products | ✅ Public |
| `POST` | `/api/products` | Create product (supports multipart image) | ✅ Public |
| `PUT` | `/api/products/{id}` | Update product details / image | 🔒 Yes |
| `DELETE` | `/api/products/{id}` | Delete product | 🔒 Yes |

### 📊 Analytics (`/api/analytics`)
| Method | Endpoint | Description | Public? |
|---|---|---|---|
| `POST` | `/api/analytics/visitor` | Record visitor impression | ✅ Yes |
| `POST` | `/api/analytics/signin` | Record login analytics event | ✅ Yes |
| `GET` | `/api/analytics/stats` | Retrieve platform traffic and analytics summary | ✅ Yes |

### 🔔 Real-Time Notifications & WebSocket
- **WebSocket Connection**: Connect STOMP client to `/ws` (with SockJS fallback).
- **Subscribe Topic**: `/topic/orders` (or user-specific notification channels).
- **Server-Sent Events (SSE)**: Stream real-time events via `GET /notifications/sse`.

---

## 📂 Project Architecture

```
src/main/java/com/order/app/
├── config/              # Security, CORS, WebSocket, OpenAPI, ModelMapper
│   └── filter/          # JwtAuthFilter (JWT extraction & validation)
├── controller/          # REST Controllers (Auth, Product, Order, Analytics, User)
├── dto/                 # Request & Response Data Transfer Objects
├── enums/               # OrderStatus, Role, NotificationType
├── exceptions/          # GlobalExceptionHandler and Custom Exceptions
├── model/               # JPA Entities (User, Order, OrderItem, Product, Address)
├── repositories/        # Spring Data JPA Repositories
├── service/
│   ├── interfaces/      # Business Service contracts
│   └── impl/            # Implementation classes with business logic
└── utils/               # JWT helper utilities and OTP generators
```

---

## 📄 License
This project is licensed under the MIT License - see repository details for specifics.
