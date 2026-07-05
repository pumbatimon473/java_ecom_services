## 📘 1. Abstract

This project presents a scalable, modular e-commerce platform built using Java and Spring Boot.
The application is designed following microservice architecture, enabling independent development and deployment of core
services like user authentication, product management, cart handling, order processing, and real-time notifications.

The system integrates **Spring Authorization Server** to provide secure OAuth2-based user authentication and JWT issuance,
ensuring robust access control across services. **Elasticsearch** is used for flexible and performant product search,
while **Kafka** enables event-driven communication between services such as order processing and email notifications.

The cart management is handled using **MongoDB and Redis**, ensuring fast access and persistence of user sessions.
**Stripe** is integrated for payment processing with secure redirect handling. A dedicated **notification service** is used to
send transactional emails via Gmail SMTP, triggered by Kafka events. All components are containerized using Docker, and
observability is enhanced through structured logging using Logback.

---

## 📘 2. Introduction
### 2.1 Background

E-commerce platforms are increasingly shifting toward microservice architectures to improve scalability, maintainability,
and deployment agility. Traditional monolithic applications often struggle with performance bottlenecks and development
delays as the codebase grows. By decoupling functionalities into isolated services, microservices help streamline
development and improve system resilience.

This project, titled **"Java E-Commerce Platform"**, is a full-featured backend implementation for a shopping application,
inspired by real-world use cases and modern design principles. It aims to demonstrate not only CRUD operations but also
the integration of advanced components like distributed caching, real-time messaging, search indexing, and
email notifications.

---

### 2.2 Motivation

The motivation behind building this project includes:

- Applying **modern backend principles** using Spring Boot
- Gaining hands-on experience with **microservice communication patterns**
- Integrating **search**, **payments**, and **notifications** in an event-driven architecture
- Building a **production-ready** backend that is secure, scalable, and extensible

---

### 2.3 Goals

This project seeks to:

- Provide a modular, extensible foundation for an e-commerce backend
- Decouple authentication and user management from business logic
- Use **Spring Authorization Server** and **JWTs** to secure resource access
- Leverage **Kafka** for asynchronous communication
- Implement efficient **cart management** with MongoDB and Redis
- Enable **payment link-based checkout** using Stripe
- Send **email confirmations** using Gmail SMTP triggered by Kafka events

---

### 2.4 Key Highlights
- Modular microservice design
- Secure OAuth2-based login
- Role-based user access control
- Product search via Elasticsearch (supporting fuzzy, multi-field matching)
- Redis-based cart caching
- Kafka event publishing and consumption
- Automated email notifications (HTML/MIME)
- Payment integration using Stripe
- Docker-based local development setup

---

## 📐 3. System Architecture

The e-commerce platform follows a microservice architecture, promoting separation of concerns, scalability, and independent deployment.

---

### 3.1 Architecture Overview

The system is composed of four independently deployable microservices:

| Microservice         | Port | Responsibility                                                                 |
|----------------------|------|--------------------------------------------------------------------------------|
| auth_service         | 8090 | Handles user registration, login, OAuth2 authorization, and JWT token issuance |
| java_ecom (core app) | 8080 | Manages product catalog, inventory, orders, and integrates payment gateway     |
| cart_service         | 8100 | Handles customer carts using MongoDB for persistence and Redis for caching     |
| notification_service | 8110 | Sends email notifications triggered by Kafka events (e.g., order placement)    |

---

### 3.2 Architecture Diagram
```mermaid
                    ┌────────────────────────────┐
                    │     Auth Service (8090)    │
                    │ - Spring Authorization     │
                    │ - JWT Issuance             │
                    └────────────┬───────────────┘
                                 │
                         [ Access Token ]
                                 │
                    ┌────────────▼────────────┐
                    │     API Gateway (TBD)   │
                    │      (Optional Layer)   │
                    └────────────┬────────────┘
                                 │
        ┌────────────────────────┼────────────────────────┐
        │                        │                        │
┌───────▼───────┐      ┌────────▼────────┐      ┌────────▼────────┐
│   Core App    │      │  Cart Service   │      │ Notification Svc│
│ (java_ecom)   │      │  (Mongo + Redis)│      │ (Email + Kafka) │
│ - Products    │      │ - Cart ops      │      │ - Kafka Listener│
│ - Orders      │      │ - Checkout      │      │ - Sends Email   │
│ - Payments    │      │ - Redis Cache   │      └─────────────────┘
│ - Kafka Prod  │      │ - Kafka Prod    │
└──────┬────────┘      └─────────────────┘
       │
       │
┌──────▼────────────┐
│  Elasticsearch    │
│ - Index Products  │
│ - Search Support  │
└───────────────────┘
```

---

### 3.3 Inter-Service Communication

| Source Service     | Target Service | Purpose                                | Mode       |
|--------------------|----------------|----------------------------------------|------------|
| `cart_service`     | `java_ecom`    | Validate product/inventory on checkout | HTTP REST  |
| `cart_service`     | Kafka Topic    | Publish `OrderCreatedEvent`            | Kafka Pub  |
| `java_ecom`        | Kafka Topic    | Publish `OrderPlacedEvent`             | Kafka Pub  |
| `notification_svc` | Kafka Topic    | Listen for order events                | Kafka Sub  |
| `all services`     | `auth_service` | Validate JWT access tokens             | OAuth2 JWT |

---

### 3.4 Datastores

| Component              | Technology    | Usage                                         |
|------------------------|---------------|-----------------------------------------------|
| `auth_service`         | MySQL         | User credentials, clients, and token metadata |
| `java_ecom`            | MySQL         | Products, inventory, orders, invoices         |
| `cart_service`         | MongoDB       | Customer cart documents                       |
| `cart_service`         | Redis         | Cached carts for fast lookup                  |
| `elasticsearch`        | ElasticSearch | Product indexing and search                   |
| `notification_service` | None          | Stateless, uses SMTP and Kafka                |

---

### 3.5 External Integrations
- **Stripe Payments**: Used by `java_ecom` to generate payment links and confirm transactions
- **Gmail SMTP**: Used by `notification_service` to send order confirmation emails
- **Kafka**: Used as the event bus to decouple services and enable async workflows

---

## ✅ 4. Features Breakdown

This section provides a detailed summary of the core features implemented in each microservice and highlights how they
collectively enable end-to-end functionality for the e-commerce system.

---

### 4.1 auth_service (Port: 8090)

**Purpose**: Centralized OAuth2-based authentication and authorization service for all microservices.

**Key Features**:

| Feature                             | Description                                                              |
|-------------------------------------|--------------------------------------------------------------------------|
| ✅ OAuth2 Authorization Server       | Issued access and refresh tokens for registered clients                  |
| ✅ `RegisteredClientRepository` (DB) | OAuth2 clients persisted in a relational DB instead of in-memory         |
| ✅ User Authentication (ROPC grant)  | Resource Owner Password Credentials flow supported using `/oauth2/token` |
| ✅ JWT Token Support                 | Access tokens are JWTs signed and validated by other services            |
| ✅ User Repository                   | Stores `User` entities with roles and credentials                        |
| ✅ Secure Login                      | Validates user credentials and issues tokens with roles and claims       |
| ✅ JWKS Endpoint                     | Supports `/.well-known/jwks.json` for token verification                 |


**Token Claims**:

- `user_id`, `email`, `role`, etc., are embedded within JWT for downstream services to use.

---

### 4.2 java_ecom (Core App – Port: 8080)

**Purpose**: The primary backend that manages product catalog, inventory, orders, payments, and event production.

**Key Features**:

| Module           | Feature                                                                               |
|------------------|---------------------------------------------------------------------------------------|
| 🛍 **Products**  | CRUD for product catalog, images, and categories                                      |
| 📦 **Inventory** | Real-time inventory tracking per product                                              |
| 💳 **Payments**  | Stripe-based payment link generation and callback                                     |
| 📜 **Orders**    | Order creation, checkout, and status management                                       |
| 📇 **Invoices**  | Order-based invoice generation for sellers                                            |
| 🔍 **Search**    | Product search via Elasticsearch integration                                          |
| 🔁 **Kafka**     | Publishes `OrderPlacedEvent` after successful payment                                 |
| 🛡 **Security**  | Validates JWTs issued by `auth_service` using `spring.security.oauth2.resourceserver` |


**Elasticsearch Integration**:

- Maintains a searchable index (product_index)
- Supports full-text search with CriteriaQuery
- Syncs product data to ES on update/insert
- Price range queries supported

---

### 4.3 cart_service (Port: 8100)

**Purpose**: Handles cart operations with document-based storage in MongoDB and performance optimization using Redis.

**Key Features**:

| Feature                 | Description                                                         |
|-------------------------|---------------------------------------------------------------------|
| 🛒 CartSession Model    | MongoDB document for tracking active carts by `customerId`          |
| 🧾 Add to Cart / Remove | Supports adding, updating, removing products with quantity          |
| 🧪 Validation           | Validates product details via synchronous call to `java_ecom`       |
| 💰 Price Lock           | Product price at time of addition is locked for consistency         |
| ✅ Checkout API          | Sends cart info to `java_ecom` to place the order                   |
| 🔁 Kafka Integration    | Publishes `OrderCreatedEvent` after checkout request                |
| ⚡ Redis Caching         | Caches `CartDocument` using `@Cacheable`, custom `RedisCacheConfig` |


**Redis Notes**:

- Serializes cart documents using `GenericJackson2JsonRedisSerializer`
- Caches active cart using key: `customerId`

---

### 4.4 notification_service (Port: 8110)

**Purpose**: Stateless service to consume Kafka events and send email notifications via SMTP.

**Key Features**:

| Feature               | Description                                                    |
|-----------------------|----------------------------------------------------------------|
| 📩 Email Delivery     | Sends order confirmation email using Gmail SMTP                |
| 🔁 Kafka Consumer     | Listens to `order-placed-events` and parses `OrderPlacedEvent` |
| 📊 Logging            | Logs delivery success/failure using SLF4J + Logback            |
| 📧 Rich HTML Support  | Uses `MimeMessageHelper` to send formatted HTML emails         |
| 🔐 Mail Configuration | Reads mail config using `@ConfigurationProperties` binding     |
| 🧪 Custom Logging     | `logback-spring.xml` logs only consumer-related logs to file   |


**Email Types**:

- `SimpleMailNotificationService`: plain text fallback
- `MimeMailNotificationService`: rich HTML with summary tables

---

## 🛠️ 5. Implementation Details

This section presents a detailed walkthrough of the core implementation components across all four microservices in the
Java E-Commerce Platform. It highlights the architectural decisions, code structure, business logic, and integration
strategies that underpin the project.

## 📦 5.1 Product Module

The **Product module** in the `java_ecom` core service is responsible for managing all product-related data and operations.
It supports standard CRUD operations, product-category management, and integrates with Elasticsearch for search optimization.
This module is essential for populating product listings, search functionality, and maintaining catalog consistency.

### 5.1.1 Responsibilities

* Create, update, delete, and retrieve product data.
* Organize products by category.
* Validate product information before persistence.
* Integrate with Elasticsearch for full-text search and filtering.
* Support both basic and detailed product views.
* Maintain product associations like inventory and images.

---

### 5.1.2 Entity Design

#### `Product`

```java
@Entity
public class Product extends BaseModel {
    private String name;
    private String description;
    private BigDecimal price;

    @ManyToOne
    @JoinColumn(name = "category_id")
    private ProductCategory category;

    @OneToOne
    @JoinColumn(name = "image_id")
    private ProductImage image;

    private Long sellerId;

    @OneToOne(mappedBy = "product")
    private ProductInventory inventory;
}
```

* Each `Product` has a unique ID, name, description, and price.
* Products are categorized using a many-to-one relationship with `ProductCategory`.
* Product images and inventory are modeled as separate entities.

#### `ProductCategory`

```java
@Entity
public class ProductCategory extends BaseModel {
    private String name;
}
```

* Represents hierarchical grouping of products.
* Used for filtering and organization in UI.

#### `ProductImage`

```java
@Entity
public class ProductImage extends BaseModel {
    @ElementCollection
    private List<String> imageUrls;
}
```

* Supports multiple image URLs for a single product.

#### `ProductInventory`

```java
@Entity
public class ProductInventory extends BaseModel {
    private Integer quantityAvailable;
    private Integer quantityReserved;  // can be used for locking the product which are added to the carts
}
```

* Tracks available and reserved stock for each product.

---

### 5.1.3 Data Access Layer

* `IProductRepository` extends `JpaRepository<Product, Long>`, providing built-in methods and custom query support.
* Similar repositories exist for `ProductCategory`, `ProductImage`, and `ProductInventory`.

---

### 5.1.4 Service Layer

* Business logic resides in `ProductService`, which implements `IProductService`.

#### Key Operations:

* `createProduct`: Validates and saves product and its related entities.
* `getProductById`: Fetches full product detail including category and image.
* `updateProduct`: Updates existing product info safely.
* `deleteProduct`: Deletes a product after checking dependent data (e.g., cart items).

---

### 5.1.5 Controller Layer

* `ProductController` exposes REST endpoints at `/api/products`.

#### Example Endpoints:

* `POST /api/products` – Create product.
* `GET /api/products/{id}` – Fetch full product info.
* `GET /api/products/basic-info/{id}` – Lightweight DTO for inter-service calls (e.g., from cart_service).
* `GET /api/products/by-category/{id}` – Products filtered by category.

---

### 5.1.6 Elasticsearch Integration

A separate mapping class `ESProduct` is used for indexing product details in Elasticsearch.
A dedicated repository (`ESProductRepository`) and service layer (`ESProductSearchService`) are responsible for:

* Indexing new/updated products.
* Deleting products from ES index on deletion.
* Handling search queries using `CriteriaQuery`.

Elasticsearch product data is synchronized at app startup using `ElasticSyncService`.

---

### 5.1.7 Caching

* Frequently accessed product data (e.g., basic product info) can be cached using `@Cacheable` for performance improvement.

---

### 5.1.8 Validation & Error Handling

* Custom exceptions like `ProductNotFoundException`, `InvalidProductException` ensure graceful error handling.
* Validation is done at DTO and service levels before persisting entities.

---

### 5.1.9 Design Strengths

* **Separation of concerns**: Product metadata, images, and inventory are modeled separately.
* **Scalability**: Elasticsearch integration allows fast and flexible product search.
* **Extensibility**: Easily supports enhancements like tagging, reviews, or ratings.

---

### 5.1.10 Summary

The Product module forms the backbone of the catalog functionality in the e-commerce system.
Its clean domain-driven design, efficient indexing via Elasticsearch, and modular layering ensures robustness and scalability.

---

## 💰 5.2 Order Module

The **Order module** in the `java_ecom` core service handles the full lifecycle of customer orders
—from creation upon cart checkout to invoice generation and status tracking.
This module plays a pivotal role in order fulfillment and inter-service communication via Kafka.

---

### 5.2.1 Responsibilities

* Create orders from cart data post-checkout.
* Persist order and item-level details.
* Support retrieval of order history and invoices.
* Coordinate with inventory and payment systems.
* Emit Kafka events for downstream services (e.g., notifications, invoicing).
* Update order status post-payment.

---

### 5.2.2 Entity Design

#### `Order`

```java
@Entity
public class Order extends BaseModel {
    private Long customerId;

    @Enumerated(EnumType.STRING)
    private OrderStatus status;

    private String transactionId;

    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL)
    private List<OrderItem> orderItems;

    private BigDecimal totalAmount;
}
```

* Each order is uniquely associated with a customer.
* The `status` field tracks stages like PENDING, PLACED, etc.
* `transactionId` is updated post successful payment.
* `orderItems` contain line-level purchase data.

#### `OrderItem`

```java
@Entity
public class OrderItem extends BaseModel {
    private Long productId;
    private Integer quantity;

    @ManyToOne
    @JoinColumn(name = "order_id")
    private Order order;

    private BigDecimal priceAtPurchase;  // can be used to lock the price at which the item was purchased
    
    @ManyToOne
    @JoinColumn(name = "invoice_id")
    @JsonManagedReference
    private Invoice invoice;
}
```

* Stores product quantity and price information at the time of purchase.

---

### 5.2.3 Enums

```java
public enum OrderStatus {
    PENDING, PLACED, SHIPPED, OUT_FOR_DELIVERY, DELIVERED, CANCELLED
}
```

---

### 5.2.4 Data Access Layer

* `IOrderRepository` and `IOrderItemRepository` extend Spring Data `JpaRepository`.
* Support for basic CRUD and custom queries by customer/order ID.

---

### 5.2.5 Service Layer

#### `OrderService` implements `IOrderService`

Key Responsibilities:

* `createOrderFromCartItems(List<CartItemDto>)`: Converts cart data to order + items.
* `confirmOrderPayment(orderId, transactionId)`: Marks order as placed and saves transaction ID.
* `getOrderDetails(orderId)`: Fetch full details including items and invoice summary.

---

### 5.2.6 Kafka Integration

#### Outgoing Kafka Events:

* **`OrderCreatedEvent`** – Emitted after cart checkout. Consumed internally for analytics.
* **`OrderPlacedEvent`** – Emitted after successful payment. Consumed by notification_service for email dispatch.

Kafka topic names are registered programmatically via `InitializeKafkaTopics`.

---

### 5.2.7 Invoice Generation

* Upon order placement, `InvoiceService` groups items by seller and creates seller-specific invoices.
* Each `Invoice` contains order items, seller info, and total.
* Response structure includes customer info, order metadata, and grouped invoices.

```java
public class Invoice {
    private Long invoiceId;
    private SellerInfo sellerInfo;
    private List<OrderItemDto> orderItems;
    private BigDecimal invoiceTotal;
}
```

* Endpoint `/api/orders/{orderId}/invoices` returns the breakdown.

---

### 5.2.8 Controller Layer

Exposed via `OrderController` at `/api/orders`.

Key Endpoints:

* `POST /api/cart/checkout` – Invoked by cart_service.
* `POST /api/orders/{orderId}/confirm` – Invoked post-payment.
* `GET /api/orders/{orderId}` – Fetch single order.
* `GET /api/orders/{orderId}/invoices` – Get order-specific invoices.

---

### 5.2.9 Error Handling

Custom exceptions include:

* `OrderNotFoundException`
* `EmptyCartException`
* `PaymentConfirmationException`

Errors are translated to user-friendly messages via `@ControllerAdvice`.

---

### 5.2.10 Summary

The Order module is a robust transaction engine. It reliably processes cart data, tracks order progress,
and facilitates downstream flows via Kafka and invoice generation.
Its clean design and extensibility (e.g., adding delivery tracking) make it production-grade and adaptable.

---

## 💸 5.3 Payment Module

The **Payment module** in the `java_ecom` service is responsible for integrating third-party payment providers (such as Stripe),
initiating transactions, and confirming payment success.
It also connects the financial side of order processing with the order management system.

---

### 5.3.1 Responsibilities

* Generate payment links via external providers (e.g., Stripe).
* Track transaction status using a callback endpoint.
* Update order status upon payment confirmation.
* Emit Kafka events to trigger post-payment processes (notifications, invoice generation).

---

### 5.3.2 Architecture

The payment module uses **adapter pattern** to support multiple payment gateways.
The interface `IPaymentGatewayAdapter` is implemented by:

* `StripePaymentGatewayAdapter` (primary)
* `RazorpayPaymentGatewayAdapter`

This allows pluggable payment providers without affecting the core business logic.

---

### 5.3.3 Interface: IPaymentGatewayAdapter

```java
public interface IPaymentGatewayAdapter {
    String createPaymentLink(Order order, Customer customer);

    PaymentTransaction getPaymentTransaction(String sessionId);
}

```

Each payment provider implements its own logic for generating a payment link and verifying transaction success.

---

### 5.3.4 Stripe Integration

`StripePaymentGateway` uses the official Stripe Java SDK:

**Reference Doc**:
- Use the API to create and manage payment links
    - https://docs.stripe.com/payment-links/api#post-payment-invoices

- Testing: Simulate payments to test your integration
    - https://docs.stripe.com/testing

* The payment request includes order metadata (total amount, customer info, product summary).
* A redirect URL is set using `setAfterCompletion` to bring the user back to the application after successful payment.

Example Redirect URL:

```
https://ecom-app.com/api/payment/confirmation?session_id={CHECKOUT_SESSION_ID}
```

---

### 5.3.5 CreatePaymentLinkRequest DTO

```java
@Getter
@Setter
public class CreatePaymentLinkRequestDto {
    // private Long customerId;
    private Long orderId;
}
```

* Sent to the payment service to generate a payment link.
* Preserves product summary for transparency and fraud protection.

---

### 5.3.6 Callback Handling

After payment is completed, Stripe redirects the user to `/api/payment/confirmation` with `session_id`. This triggers:

1. Payment confirmation via `paymentGateway.getPaymentTransaction(sessionId)`
2. Update to order status → `PLACED`
3. Transaction ID recorded against the order
4. Product inventory is updated
5. Kafka event `OrderPlacedEvent` published

---

### 5.3.7 Controller Layer

```java
@RestController
@RequestMapping("/api/payment")
public class PaymentController {
    
    @PostMapping("/link")
    public ResponseEntity<String> generatePaymentLink(@RequestBody PaymentRequest request) { ... }

    @PostMapping("/confirmation")
    public ResponseEntity<String> confirmPayment(@RequestParam String transactionId) { ... }
}
```

The first endpoint returns the payment link; the second processes Stripe’s redirect and finalizes the order.

---

### 5.3.8 Kafka Integration

Upon successful payment:

* An `OrderPlacedEvent` is published.
* It contains full order summary, transaction ID, and customer info.

This event is consumed by:

* **Notification Service** – sends confirmation email.
* **Internal listener** – triggers invoice generation and analytics logging.

---

### 5.3.9 Error Handling

Custom exceptions:

* `PaymentLinkCreationException`
* `PaymentDetailsNotFoundException`
* `PaymentTransactionRetrievalException`

These are handled via global exception resolvers and mapped to proper HTTP responses.

---

### 5.3.10 Summary

The payment module seamlessly integrates external gateways like Stripe while maintaining extensibility and
separation of concerns. It leverages adapter pattern, robust callback handling, and Kafka messaging for scalable post-payment flows.
The design is well-suited for e-commerce platforms expecting future payment methods and transactional transparency.

---

## 🛒 5.4 Cart Module

The **Cart Module** is implemented as a separate microservice `java_ecom_cart_service` responsible for managing customer carts.
It supports session-based cart lifecycles, uses MongoDB for persistence, Redis for caching,
and integrates with the main e-commerce service for product validation and checkout processing.

---

### 5.4.1 Responsibilities

* Maintain a shopping cart per customer (active session).
* Support cart item addition, removal, and quantity updates.
* Validate product details via `java_ecom` service.
* Sync cart data in Redis for fast read access.
* Trigger checkout by forwarding the order to the main service.

---

### 5.4.2 Architecture

* **Database:** MongoDB
* **Cache:** Redis (via Spring Cache abstraction)
* **Inter-service Communication:** REST using `RestTemplate`
* **Security:** OAuth2 Resource Server (verifies JWT access token)

The cart microservice communicates directly with the `java_ecom` service to validate product existence and price.

---

### 5.4.3 MongoDB Model Design

**CartDocument.java**

```java
@Getter
@Setter
@Document(collection = "cart")
public class CartDocument extends MongoBaseModel implements Serializable {
    @Field(name = "customer_id")
    private Long customerId;

    @Field(name = "status")
    private CartStatus status;  // ACTIVE, CHECKED_OUT

    @Field
    private List<CartItemDocument> items;
}
```

**CartItemDocument.java**

```java
@Getter
@Setter
//@Builder  // Disabled builder as a default CTOR is required for deserialization by Redis
public class CartItemDocument implements Serializable {
    @Field
    private String id = UUID.randomUUID().toString();

    @Field(name = "product_id")
    private Long productId;

    @Field(name = "product_name")
    private String productName;

    @Field(name = "primary_image_url")
    private String primaryImageUrl;

    @Field
    private Integer quantity;

    @Field(name = "price_at_addition")
    private BigDecimal priceAtAddition;

    @Override
    public boolean equals(Object o) {
        if (o == null || getClass() != o.getClass()) return false;
        CartItemDocument that = (CartItemDocument) o;
        return Objects.equals(productId, that.productId);
    }

    @Override
    public int hashCode() {
        return Objects.hash(productId);
    }
}
```

---

### 5.4.4 API Endpoints

```http
POST /api/cart/products       → Add product to cart
PATCH /api/cart/products/{id} → Update quantity
DELETE /api/cart/products/{id}→ Remove product
GET /api/cart                 → Fetch current cart
POST /api/cart/checkout       → Checkout and place order
```

Each endpoint extracts the `user_id` from the JWT token.

---

### 5.4.5 Product Validation

Before adding a product, the service calls:

```http
GET /api/products/basic-info/{id}
```

* Ensures product exists and matches name, image, and price.
* Prevents tampered client data from polluting the cart.

Implemented via `EComAppClient.java` (RestTemplate wrapper).

---

### 5.4.6 Redis Caching

```java
@Cacheable(value = "activeCart", key = "#customerId")
public CartDocument getCart(Long customerId)
```

* Caches active cart reads
* Auto-evicted on cart update or checkout via `@CacheEvict`

**Custom Redis Serializer:** Uses `GenericJackson2JsonRedisSerializer` + JavaTimeModule to handle `LocalDateTime`.

---

### 5.4.7 Cart Lifecycle

* A cart is tied to an **active customer session**.
* Upon first product addition, a new cart is created if none exists.
* When the cart is checked out:

    * Status is changed to `CHECKED_OUT`
    * The cart becomes immutable
    * Redis cache is cleared

---

### 5.4.8 Checkout Flow

* `POST /api/cart/checkout` triggers validation and hands over the cart to `java_ecom` using REST.
* `java_ecom` responds with an `orderId`.
* A `CartCheckoutEvent` can also be emitted via Kafka (for full async support — hybrid pattern).
* Current design uses **synchronous order creation** + **async Kafka-based notifications** post-payment.

---

### 5.4.9 Security

The service validates JWT access tokens via `spring-boot-starter-oauth2-resource-server`.

```java
@AuthenticationPrincipal Jwt jwt
```

This provides the `customerId` for cart scoping.

---

### 5.4.10 Key Design Decisions

| Decision                        | Justification                                                  |
|---------------------------------|----------------------------------------------------------------|
| **MongoDB**                     | Flexible schema for dynamic cart structures                    |
| **Redis Caching**               | Improve performance for frequent cart reads                    |
| **Decoupled Service**           | Enables independent scaling of cart operations                 |
| **Product Validation via REST** | Ensures data consistency                                       |
| **Hybrid Sync-Async Checkout**  | Provides instant feedback while enabling eventual side effects |

---

### 5.4.11 Summary

The Cart Module is optimized for speed, reliability, and extensibility. It leverages modern patterns like caching,
async-safe product validation, and domain separation.
Its integration with MongoDB and Redis provides a highly performant cart experience even under scale.

---

## 🔔 **5.5 Notification Module**

The Notification Module enables real-time email communication with customers based on critical system events.
It is designed as a decoupled microservice that listens to Kafka topics and delivers transactional emails
(e.g., order confirmations) securely and reliably.

---

#### **5.5.1 Objectives**

* Consume Kafka events (`OrderPlacedEvent`) and notify customers upon successful order placement.
* Support multiple email formats including plain text and rich MIME emails.
* Track and log email delivery status for audit and monitoring purposes.
* Be loosely coupled with the rest of the system to enable independent scaling and maintenance.

---

#### **5.5.2 Design Overview**

The Notification Service (`java_ecom_notification_service`) operates as a **standalone microservice**,
communicating with the rest of the system through **Kafka** and **SMTP**.
Its architecture ensures that order confirmation emails are reliably delivered after a customer successfully places an order.

**Key Characteristics:**

* **Consumer-Driven**: Listens to `order-placed-events` Kafka topic.
* **Email Sending Logic**: Implemented through Spring's `JavaMailSender`.
* **Format Strategy**: Supports two pluggable email formats:

    * **Plain Text** via `SimpleMailNotificationService`
    * **Rich MIME/HTML** via `MimeMailNotificationService`
* **Logging**: Logs both success and failure of email delivery using SLF4J + Logback.

---

#### **5.5.3 Technology Stack**

| Feature                  | Technology Used                        |
|--------------------------|----------------------------------------|
| Email Delivery           | Gmail SMTP (`JavaMailSender`)          |
| Event Consumption        | Apache Kafka + Spring Kafka            |
| Logging                  | SLF4J + Logback                        |
| Configuration Management | Spring Boot + `application.properties` |
| Message Format           | MIME (HTML) / Simple Mail              |

---

#### **5.5.4 Key Components**

* **`OrderPlacedEventListener`**

    * Annotated with `@KafkaListener`, consumes `OrderPlacedEvent` from the topic.
    * Delegates the notification to the chosen implementation of `IEmailNotificationService`.

* **`IEmailNotificationService`**

    * Interface with two primary methods:

        * `sendNotification(to, subject, message)`
        * `sendOrderPlacedNotification(event)`

* **`SimpleMailNotificationService`**

    * Sends plain text emails using `SimpleMailMessage`.

* **`MimeMailNotificationService`**

    * Sends rich HTML emails using `MimeMessageHelper`.

* **`JavaMailConfig` + `SpringMailConfigProperties`**

    * Configures SMTP credentials using external properties.

---

#### **5.5.5 Email Sample Output**

**Plain Text:**

```
Subject: Your Order #35 is Confirmed

Thank you Pumba for shopping with us.
Total Amount: Rs 559.00/-
Transaction ID: pi_3Rdx8a...

Order Summary:
SUROSKIE Rosanna Rose Face Mask 50ml x 1

Your order will be shipped within the next 24 hours.
```

**HTML (MIME):**

```html
<h2>Order Confirmation - Order #37</h2>
<p>Thank you Pumba for shopping with us!</p>
<p><strong>Transaction ID:</strong> pi_3RdxLVSF...</p>
<p><strong>Total Amount:</strong> Rs 669.00/-</p>
<h4>Order Summary:</h4>
<table>
  <tr><th>Product</th><th>Quantity</th></tr>
  <tr><td>Hamam Soap</td><td>2</td></tr>
  <tr><td>Face Mask 50ml</td><td>1</td></tr>
</table>
```

---

#### **5.5.6 Logging & Observability**

* Configured via `logback.xml`.
* Custom rolling file appender: `logs/kafka_notification_events.log`.
* Captures only Kafka consumer logs for clean analytics and debugging.

---

#### **5.5.7 Security Considerations**

* Email credentials are externalized using environment variables.
* `spring.mail.username` and `spring.mail.password` are injected securely.
* Deserialization safeguards are added using:

  ```
  spring.kafka.consumer.properties.spring.json.trusted.packages=com.project.ecom.kafka.events
  ```

---

#### **5.5.8 Future Enhancements**

* Support for SMS and Push Notifications.
* Integration with third-party email services (e.g., Mailgun, SendGrid).
* Email templating engine (e.g., Thymeleaf or Freemarker) for rich UI consistency.
* Retry queues and DLQ (Dead Letter Queue) in case of email failures.

---

## 🔍 **5.6 Search Module (Elasticsearch)**

The Search Module provides full-text and category-based product search capability.
It is implemented using **Elasticsearch** for high-speed, flexible, and scalable querying over large product datasets.
The module is built as part of the core `java_ecom` application but designed for loose coupling and scalability.

---

#### **5.6.1 Objectives**

* Enable search by product name, description, and category.
* Support pagination, filtering (e.g., price range), and fuzzy matches.
* Ensure near real-time synchronization between primary database and Elasticsearch index.
* Expose REST endpoints for frontend search integration.

---

#### **5.6.2 Design Overview**

The search system follows a **hybrid search architecture**:

* **Primary Data Source**: MySQL (relational, normalized data).
* **Search Engine**: Elasticsearch (denormalized, optimized for querying).
* **Sync Strategy**: On product create/update/delete, the product document is synced with Elasticsearch using a repository layer.

A dedicated package `com.project.ecom.es` encapsulates all Elasticsearch-specific components:

* Mapping Class: `ESProduct`
* Repository: `ESProductRepository`
* Query Service: `ESProductSearchService`
* Mapper: `ProductMapper` (to convert `Product` → `ESProduct`)
* Config: `ElasticsearchClientConfig`

---

#### **5.6.3 Elasticsearch Index Design**

* **Index Name**: `product_index`
* **Document Type**: `ESProduct`
* **Fields**:

| Field             | Type           | Purpose                                         |
|-------------------|----------------|-------------------------------------------------|
| `id`              | `Long`         | Product identifier                              |
| `name`            | `Text`         | Full-text search (analyzed)                     |
| `category`        | `MultiField`   | `Text` for search, `Keyword` for filtering/sort |
| `description`     | `Text`         | Full-text search (analyzed)                     |
| `price`           | `Scaled_Float` | Range-based filtering with fixed precision      |
| `primaryImageUrl` | `Keyword`      | Used as-is (no analysis)                        |

```java
@Document(indexName = "product_index")
public class ESProduct {
    @Id
    private Long id;

    @Field(type = FieldType.Text)
    private String name;

    @MultiField(
        mainField = @Field(type = FieldType.Text, analyzer = "standard"),
        otherFields = {
            @InnerField(suffix = "raw", type = FieldType.Keyword)
        }
    )
    private String category;

    @Field(type = FieldType.Text, analyzer = "standard")
    private String description;

    @Field(type = FieldType.Scaled_Float, scalingFactor = 100)
    private BigDecimal price;

    @Field(type = FieldType.Keyword)
    private String primaryImageUrl;
}
```

---

#### **5.6.4 Supported Search Features**

| Feature                 | Status     | Description                                               |
|-------------------------|------------|-----------------------------------------------------------|
| Name/Description search | ✅          | `findByNameContaining()` and Criteria-based matching      |
| Category filter         | ✅          | Via keyword field in multi-field (`category.raw`)         |
| Price range filter      | ✅          | Range queries with Criteria API or derived methods        |
| Fuzzy search            | ⚠️ Partial | Can be enhanced using `QueryBuilders` or custom analyzers |
| Pagination              | ✅          | Supported via `Pageable` interface                        |

---

#### **5.6.5 Query Implementations**

The system supports **two main querying strategies**:

1. **Derived Query Methods (Simple use-cases)**

   ```java
   Page<ESProduct> findByNameContaining(String name, Pageable pageable);
   List<ESProduct> findByDescriptionContainingAndPriceBetween(...);
   ```

2. **Criteria API (Flexible + Safe)**

   ```java
   Criteria criteria = new Criteria("name").matches(query);
   CriteriaQuery query = new CriteriaQuery(criteria, pageable);
   SearchHits<ESProduct> hits = elasticsearchOperations.search(query, ESProduct.class);
   ```

---

#### **5.6.6 Data Synchronization Strategy**

On application startup, the entire `Product` dataset is synced with the `product_index`. This is achieved using:

```java
@PostConstruct
public void syncProducts() {
    List<Product> products = productRepository.findAll();
    List<ESProduct> esProducts = products.stream()
        .map(ProductMapper::mapToESProduct).toList();
    esProductRepository.saveAll(esProducts);
}
```

For ongoing updates, you can extend the product service to ensure `save()` or `delete()` triggers ES sync.

---

#### **5.6.7 Elasticsearch Configuration**

* Defined using `ElasticsearchClientConfig` which extends `ElasticsearchConfiguration`.
* Connects to a local Docker-based ES instance:

  ```
  @Override
  public ClientConfiguration clientConfiguration() {
      return ClientConfiguration.builder()
          .connectedTo("localhost:9201")
          .build();
  }
  ```

---

#### **5.6.8 Error Handling & Enhancements**

* Handles edge cases like:

  * Query with special characters (`men's clothing`)
  * No result found: returns empty page
  * Case-insensitive queries via `Text` field type with standard analyzer

**Future Enhancements:**

* Move from Criteria API to full-featured `QueryBuilders` for fuzzy + multi-match support
* Add product boost scoring (e.g., based on popularity or rating)
* Cache popular queries using Redis

---

## 🔁 **5.7 Kafka Integration**

Apache Kafka is used to enable **event-driven communication** between microservices in the e-commerce system.
It provides a **decentralized, fault-tolerant** messaging backbone where services can **produce** and **consume** events
asynchronously.

This decoupling allows services such as `cart_service`, `java_ecom`, and `notification_service` to operate independently
while reacting to key business events (like order placement or payment success) in real time.

---

### **5.7.1 Key Objectives**

* Enable **asynchronous communication** between microservices.
* Decouple producer and consumer logic for **scalability** and **resilience**.
* Allow **side-effect workflows** (e.g., sending emails, generating invoices) to happen in the background.
* Support **event logging** and future analytics pipelines.

---

### **5.7.2 Topics and Events**

Kafka topics are created for significant business events:

| Topic Name             | Event Class         | Producer Microservice | Consumer Microservices                             |
|------------------------|---------------------|-----------------------|----------------------------------------------------|
| `order-created-events` | `OrderCreatedEvent` | `cart_service`        | `java_ecom` and `notification_service` (analytics) |
| `order-placed-events`  | `OrderPlacedEvent`  | `java_ecom`           | `notification_service`                             |

Topics are registered during application startup using:

```java
@Bean
public NewTopic orderPlacedEvents() {
    return TopicBuilder.name("order-placed-events").partitions(1).replicas(1).build();
}
```

---

### **5.7.3 Event Structure**

#### **OrderCreatedEvent**

```java
@Data
public class OrderCreatedEvent {
    private Long id;
    private Long customerId;
    private List<Long> products;
    private BigDecimal total;
    private LocalDateTime createdAt;
    private OrderStatus status;
}
```

#### **OrderPlacedEvent**

```java
@Data
public class OrderPlacedEvent {
    private Long orderId;
    private UserInfoDto customerInfo;
    private BigDecimal total;
    private LocalDateTime createdAt;
    private OrderStatus status;
    private String transactionId;
    private List<OrderItemDto> orderItems;
}
```

---

### **5.7.4 Producers and Consumers**

#### **Producers**

Each event has a dedicated producer:

```java
@Component
public class OrderCreatedEventProducer {
    private final KafkaTemplate<String, OrderCreatedEvent> kafkaTemplate;

    public void send(OrderCreatedEvent event) {
        kafkaTemplate.send("order-created-events", event);
    }
}
```

#### **Consumers**

Consumers are annotated using `@KafkaListener`. Example:

```java
@KafkaListener(topics = "${kafka.topic.order-placed}", groupId = "${spring.kafka.consumer.group-id}")
public void handleOrderPlacedEvent(OrderPlacedEvent event) {
    emailService.sendOrderPlacedNotification(event);
}
```

---

### **5.7.5 Email Notification via Kafka**

The **`java_ecom_notification_service`** listens to `order-placed-events` and sends order confirmation emails
using Gmail SMTP. It supports:

* **Plain Text Email** (via `SimpleMailNotificationService`)
* **HTML Email with Order Summary** (via `MimeMailNotificationService`)

Logging and email delivery status are captured using Logback.

---

### **5.7.6 Logging Kafka Events**

Kafka event consumption is logged using a dedicated `logback-spring.xml` file:

```xml
<logger name="com.project.ecom.notification_service.kafka.consumers" level="INFO">
    <appender-ref ref="notification_events_file"/>
</logger>
```

Logs are persisted in:

```
logs/kafka_notification_events.log
```

Sample log:

```
2025-06-24 01:53:42 INFO  OrderPlacedEventListener - :: Notification sent for order #35
```

---

### **5.7.7 Error Handling and Resilience**

* Exceptions during email delivery (e.g., SMTP failure) are caught and logged.
* Retry mechanisms (e.g., dead-letter topics) can be added later if needed.
* Trusted deserialization is enforced via:

```properties
spring.kafka.consumer.properties.spring.json.trusted.packages=com.project.ecom.kafka.events
```

---

### **5.7.8 Benefits of Kafka in the System**

| Benefit            | Description                                                      |
|--------------------|------------------------------------------------------------------|
| **Loose Coupling** | Services don't need to call each other directly                  |
| **Scalability**    | Consumers can scale independently                                |
| **Reliability**    | Durable event storage, fault-tolerant                            |
| **Observability**  | Logs and event trails support debugging                          |
| **Extensibility**  | New services can listen to events without touching existing code |

---

### **5.7.9 Future Enhancements**

* Introduce **event schemas (Avro/Protobuf)** and a schema registry.
* Add **retry and dead-letter topics**.
* Build **real-time analytics** or dashboards using Kafka Connect + Elasticsearch.

---

## 🔐 **5.8 Authentication & Authorization Module (Spring Authorization Server)**

To secure access to the e-commerce platform, the project uses **Spring Authorization Server** to implement a centralized
OAuth2-compliant **Authentication and Authorization** module. This microservice (`java_ecom_auth_service`) is responsible
for issuing, validating, and managing JWT-based access tokens for all users of the platform (customers and sellers).

This approach decouples the identity provider responsibilities from the core business logic (`java_ecom`) and
other microservices (`cart_service`, `notification_service`) and establishes a secure, extensible foundation for
API protection and user management.

---

### **5.8.1 Key Responsibilities**

| Responsibility                              | Handled By                                     |
|---------------------------------------------|------------------------------------------------|
| User registration & password encryption     | `auth_service`                                 |
| OAuth2 token issuance (via `/oauth2/token`) | `auth_service`                                 |
| Refresh token support                       | `auth_service`                                 |
| JWT validation                              | Resource servers (`java_ecom`, `cart_service`) |
| Resource protection (e.g., `/api/**`)       | All services via Spring Security               |
| Role-based access                           | spring security config - security filter chain |

---

### **5.8.2 Authorization Server Setup**

The `auth_service` is configured as an OAuth2 Authorization Server using `spring-authorization-server`. Key features:

* **Token Endpoint**: `/oauth2/token`
* **JWKS URI**: `/oauth2/jwks` (used by resource servers to verify JWTs)
* **Authorization Grant Types**: Resource Owner Password Credentials (ROPC), Client Credentials
* **Client Registration**:

  * `ecom-app`: for internal communication (client credentials)
  * `postman`: for testing apis (password + refresh token)

Sample client configuration:

```java
@Bean
public RegisteredClientRepository registeredClientRepository() {
    RegisteredClient registeredClient = RegisteredClient.withId(UUID.randomUUID().toString())
        .clientId("ecom-app")
        .clientSecret(passwordEncoder.encode("secret"))
        .authorizationGrantType(AuthorizationGrantType.PASSWORD)
        .authorizationGrantType(AuthorizationGrantType.REFRESH_TOKEN)
        .scope("read")
        .scope("write")
        .tokenSettings(TokenSettings.builder()
            .accessTokenTimeToLive(Duration.ofMinutes(15))
            .refreshTokenTimeToLive(Duration.ofDays(30))
            .build())
        .build();

    return new InMemoryRegisteredClientRepository(registeredClient);
}
```

> ✅ Later, this was migrated to a **persistent database-backed `JpaRegisteredClientRepository`**.

---

### **5.8.3 Token Flow**

**Authentication Flow (for login)**:

1. Client sends credentials to `/oauth2/token` using ROPC.
2. Server validates user and issues access token + refresh token.
3. Token is a **JWT**, signed using a private key and verifiable via JWKS URI.

**Access Flow**:

* Services like `java_ecom`, `cart_service` validate JWT on each request using:

```java
spring.security.oauth2.resourceserver.jwt.jwk-set-uri=http://localhost:8090/oauth2/jwks
```

---

### **5.8.4 Resource Server Integration**

Each microservice (e.g., `java_ecom`, `cart_service`) acts as a **resource server** and validates JWTs using Spring Security:

```java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    http
      .authorizeHttpRequests(auth -> auth.anyRequest().authenticated())
      .oauth2ResourceServer(oauth2 -> oauth2.jwt());
    return http.build();
}
```

---

### **5.8.5 User Details and Roles**

User entities (e.g., `User`, `Customer`, `Seller`) are stored in the auth service DB.

* **UserDetailsService** is customized to load users by email or username.
* **PasswordEncoder** used: BCrypt.

On token issuance, **user ID** and **roles** are embedded in JWT claims for downstream services to extract and
enforce access control.

---

### **5.8.6 Secure Inter-Service Communication**

To support secure internal calls (e.g., cart checkout → ecom backend), services can use:

* Client credentials grant (machine-to-machine)
* Custom headers with bearer tokens
    * Token propagation via HTTP headers

Example from cart service calling `/api/cart/checkout`:

```java
requestHeaders.add(HttpHeaders.AUTHORIZATION, accessToken);
```

---

### **5.8.7 Custom Token Generation**

A **custom `OAuth2TokenCustomizer`** has been implemented to:

* Inject custom claims into JWTs e.g., `user_id`, `authorities` (roles)
* Control token format and expiry
* Support refresh token lifecycle securely

---

### **5.8.8 Benefits of This Architecture**

| Benefit                        | Explanation                                                |
|--------------------------------|------------------------------------------------------------|
| **Centralized Auth**           | Separation of concerns, scalable and maintainable          |
| **Standards-based OAuth2**     | Future-proof integration with 3rd-party identity providers |
| **JWT-based stateless access** | No session management required                             |
| **Fine-grained token control** | Access and refresh tokens with configurable TTLs           |
| **Secure internal APIs**       | Inter-service trust via signed JWTs                        |

---

### **5.8.9 Future Enhancements**

* Integrate **OpenID Connect (OIDC)** for identity layer support (verifying who the user is)
* Integrate **multi-factor authentication (MFA)** or social login
* Use **API Gateway** with centralized token validation (optional)

---
