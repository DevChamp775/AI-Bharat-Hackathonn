# Design Document: Online Bookstore Platform

## Hackathon Scope (MVP)

This project is implemented as a **Minimum Viable Product (MVP)** for the hackathon.
The objective of the MVP is to validate the **core idea, user flow, and feasibility** of the platform.

### Implemented in Hackathon MVP:
- Category-wise book browsing
- Display of book details including price and store information
- Nearest store selection using simulated or static location data
- Basic order placement workflow (without full payment and delivery integration)

### Planned for Future Versions:
Advanced components such as distributed microservices, real-time inventory synchronization,
event-driven messaging, delivery service integration, and scalable caching mechanisms are
**part of the planned future architecture** and are **not fully implemented** in the hackathon version.

---

## Overview

The Online Bookstore Platform is a web-based system that connects users with local bookstores
to enable fast and convenient access to books and novels. The platform allows users to browse
books category-wise, view pricing and availability information, and place orders that can be
fulfilled by nearby stores.

The system is designed with scalability and extensibility in mind. While the hackathon
implementation focuses on core user-facing features, the architecture outlines a clear path
towards a fully distributed and production-ready system.

Key design goals:
- Modular and extensible system design
- Location-aware store selection
- Clear separation of responsibilities between components
- Support for future real-time inventory updates
- Fault-tolerant order processing (conceptual)

---

## Architecture

The system follows a **modular service-oriented architecture** in the hackathon MVP.
A fully distributed **microservices architecture** is planned for future iterations
to support scalability, fault tolerance, and real-time responsiveness.

For the hackathon implementation:
- Services may be implemented as logical modules within a single backend
- Communication is simplified while maintaining clean and well-defined interfaces

---

## High-Level Architecture (Conceptual)

```mermaid
graph TB
    subgraph "Client Layer"
        WEB[Web Application]
        MOBILE[Mobile App]
    end
    
    subgraph "API Gateway"
        GATEWAY[API Gateway]
    end
    
    subgraph "Core Services"
        CATALOG[Catalog Service]
        INVENTORY[Inventory Service]
        ORDER[Order Service]
        USER[User Service]
        LOCATION[Location Service]
    end
    
    subgraph "Integration Layer"
        STORE_INT[Store Integration Service]
        DELIVERY_INT[Delivery Integration Service]
    end
    
    subgraph "External Systems"
        STORES[Local Bookstores]
        DELIVERY[Delivery Services]
        PAYMENT[Payment Gateway]
    end
    
    subgraph "Data Layer"
        CATALOG_DB[(Catalog DB)]
        INVENTORY_DB[(Inventory DB)]
        ORDER_DB[(Order DB)]
        USER_DB[(User DB)]
    end
    
    subgraph "Event Infrastructure"
        EVENT_BUS[Event Bus]
        CACHE[Redis Cache]
    end
    
    WEB --> GATEWAY
    MOBILE --> GATEWAY
    GATEWAY --> CATALOG
    GATEWAY --> INVENTORY
    GATEWAY --> ORDER
    GATEWAY --> USER
    GATEWAY --> LOCATION
    
    CATALOG --> CATALOG_DB
    INVENTORY --> INVENTORY_DB
    ORDER --> ORDER_DB
    USER --> USER_DB
    
    INVENTORY --> STORE_INT
    ORDER --> DELIVERY_INT
    STORE_INT --> STORES
    DELIVERY_INT --> DELIVERY
    ORDER --> PAYMENT
    
    CATALOG --> EVENT_BUS
    INVENTORY --> EVENT_BUS
    ORDER --> EVENT_BUS
    EVENT_BUS --> CACHE
```

### Service Communication Patterns

The platform uses a combination of simple synchronous communication for the
hackathon MVP and planned asynchronous communication for future scalability.

#### Communication in Hackathon MVP
- **Synchronous Communication**: REST-based HTTP APIs are used for all user-facing
  operations such as browsing books, viewing details, and placing orders.
- **Module-Level Communication**: Core services such as Catalog, Inventory, Order,
  and Location operate as logical modules within a single backend application.
- **Simulated Data Flow**: Inventory availability and store proximity are handled
  using static or mock data sources for demonstration purposes.
- **Error Communication**: Errors are returned directly to the client using standard
  HTTP status codes and descriptive messages.

#### Planned Communication for Future Versions
- **Asynchronous Communication**: Event-driven messaging will be introduced for
  inventory updates, order status changes, and delivery events.
- **Real-Time Updates**: WebSocket-based communication is planned for live order
  tracking and inventory updates.
- **Caching Strategy**: A distributed caching layer (e.g., Redis) is planned to
  reduce latency for frequently accessed data.
- **External Integrations**: Secure API-based integrations will be implemented for
  payment gateways, delivery services, and bookstore systems.


## Components and Interfaces

### 1. Catalog Service

**Responsibilities:**
- Manage book metadata (title, author, description, categories)
- Handle search and filtering operations
- Maintain category hierarchies

**Key Interfaces:**
```typescript
interface CatalogService {
  searchBooks(query: SearchQuery): Promise<BookResult[]>
  getBooksByCategory(category: string): Promise<Book[]>
  getBookDetails(bookId: string): Promise<BookDetails>
  updateBookMetadata(bookId: string, metadata: BookMetadata): Promise<void>
}

interface SearchQuery {
  terms?: string
  category?: string
  priceRange?: PriceRange
  availability?: boolean
}

```

### 2. Inventory Service

**Responsibilities:**
- Track real-time inventory across all connected stores
- Handle inventory reservations during checkout
- Coordinate with store integration service for updates

**Key Interfaces:**
```typescript
interface InventoryService {
  checkAvailability(bookId: string, location: Location): Promise<StoreAvailability[]>
  reserveInventory(items: CartItem[], storeId: string): Promise<ReservationResult>
  releaseReservation(reservationId: string): Promise<void>
  updateInventory(storeId: string, bookId: string, quantity: number): Promise<void>
}

interface StoreAvailability {
  storeId: string
  quantity: number
  distance: number
  estimatedDeliveryTime: number
}
```

### 3. Order Service

**Responsibilities:**
- Process order placement and payment
- Coordinate order fulfillment with stores
- Track order status and delivery progress

**Key Interfaces:**
```typescript
interface OrderService {
  createOrder(orderRequest: OrderRequest): Promise<Order>
  getOrderStatus(orderId: string): Promise<OrderStatus>
  updateOrderStatus(orderId: string, status: OrderStatus): Promise<void>
  cancelOrder(orderId: string): Promise<CancellationResult>
}

interface OrderRequest {
  userId: string
  items: CartItem[]
  deliveryAddress: Address
  paymentMethod: PaymentMethod
}
```

### 4. Location Service

**Responsibilities:**
- Determine user location and nearby stores
- Calculate distances and delivery times
- Optimize store selection for order fulfillment

**Key Interfaces:**
```typescript
interface LocationService {
  findNearbyStores(location: Location, radius: number): Promise<Store[]>
  calculateDeliveryTime(storeLocation: Location, deliveryAddress: Address): Promise<number>
  optimizeStoreSelection(items: CartItem[], userLocation: Location): Promise<StoreSelection>
}
```

### 5. Store Integration Service

**Responsibilities:**
- Interface with individual store systems
- Synchronize inventory data
- Forward orders to appropriate stores

**Key Interfaces:**
```typescript
interface StoreIntegrationService {
  syncInventory(storeId: string): Promise<InventoryUpdate[]>
  forwardOrder(order: Order, storeId: string): Promise<StoreOrderConfirmation>
  getStoreCapacity(storeId: string): Promise<StoreCapacity>
}
```

## Data Models

### Core Entities

```typescript
interface Book {
  id: string
  title: string
  author: string
  isbn: string
  description: string
  price: number
  categories: string[]
  publishedDate: Date
  imageUrl: string
}

interface Store {
  id: string
  name: string
  address: Address
  location: GeoLocation
  operatingHours: OperatingHours
  deliveryRadius: number
  averageProcessingTime: number
}

interface Order {
  id: string
  userId: string
  items: OrderItem[]
  totalAmount: number
  status: OrderStatus
  storeId: string
  deliveryAddress: Address
  createdAt: Date
  estimatedDeliveryTime: Date
}

interface InventoryItem {
  storeId: string
  bookId: string
  quantity: number
  reservedQuantity: number
  lastUpdated: Date
}

interface User {
  id: string
  email: string
  name: string
  addresses: Address[]
  preferences: UserPreferences
  orderHistory: string[]
}

```
### Supporting Types

```typescript
interface Address {
  street: string
  city: string
  state: string
  zipCode: string
  country: string
}

interface GeoLocation {
  latitude: number
  longitude: number
}

enum OrderStatus {
  PENDING = 'pending',
  CONFIRMED = 'confirmed',
  PROCESSING = 'processing',
  OUT_FOR_DELIVERY = 'out_for_delivery',
  DELIVERED = 'delivered',
  CANCELLED = 'cancelled'
}

interface CartItem {
  bookId: string
  quantity: number
}

interface OrderItem extends CartItem {
  price: number
  title: string
}
```
## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

After analyzing the acceptance criteria and performing property reflection to eliminate redundancy, the following properties capture the essential correctness requirements:

### Property 1: Category Organization and Retrieval
*For any* book with assigned categories, querying books by that category should return the book in the results, and all returned books should belong to the specified category.
**Validates: Requirements 1.1, 1.2**

### Property 2: Book Display Completeness
*For any* book displayed to users, the display should include title, author, price, description, and current availability status from connected stores.
**Validates: Requirements 1.3, 1.4**

### Property 3: Search Functionality Across Fields
*For any* search query, if a book's title, author, or keywords contain the search terms, that book should appear in the search results.
**Validates: Requirements 2.1**

### Property 4: Multi-Criteria Filtering
*For any* combination of category, price range, and availability filters, all returned books should satisfy all applied filter criteria.
**Validates: Requirements 2.2**

### Property 5: Search Results Completeness
*For any* search results, each result should include book details and local availability information.
**Validates: Requirements 2.4**

### Property 6: Location-Based Store Display
*For any* book and user location, the displayed stores should only include those within delivery range that have the book in stock, ordered by proximity.
**Validates: Requirements 3.1, 3.4**

### Property 7: Store Information Completeness
*For any* displayed store, the information should include location, distance from user, and estimated delivery time.
**Validates: Requirements 3.2**

### Property 8: Real-Time Inventory Synchronization
*For any* inventory change at a store, the platform's availability display should reflect the updated quantity within the real-time update window.
**Validates: Requirements 3.3, 7.1**

### Property 9: Shopping Cart Consistency
*For any* book selection operation, the shopping cart should accurately reflect all selected books with correct quantities.
**Validates: Requirements 4.1**

### Property 10: Checkout Availability Verification
*For any* checkout attempt, the system should verify current availability of all cart items before allowing order completion.
**Validates: Requirements 4.2**

### Property 11: Order Creation Uniqueness
*For any* submitted order, the system should create an order record with a unique identifier that differs from all existing order identifiers.
**Validates: Requirements 4.4**

### Property 12: Optimal Store Routing
*For any* order placement, the system should route the order to the nearest store that has all required items in stock.
**Validates: Requirements 5.1**

### Property 13: Order Information Completeness
*For any* order forwarded to a store, the order details should include complete book list and delivery address information.
**Validates: Requirements 5.2**

### Property 14: Status Update Consistency
*For any* order status change event (confirmation, delivery completion), the order's status should be updated to reflect the new state.
**Validates: Requirements 5.3, 6.3**

### Property 15: Delivery Scheduling Constraints
*For any* confirmed order, the delivery should be scheduled within 4 hours of confirmation.
**Validates: Requirements 6.1**

### Property 16: Order Tracking Availability
*For any* active order, users should be able to access real-time tracking information and estimated delivery time.
**Validates: Requirements 6.2**

### Property 17: Delivery Notification Consistency
*For any* completed delivery, a confirmation notification should be sent to the user.
**Validates: Requirements 6.4**

### Property 18: Inventory Update Consistency
*For any* book sale or inventory addition, the inventory counts should be updated to reflect the change immediately.
**Validates: Requirements 7.2, 7.3**

### Property 19: Overselling Prevention
*For any* concurrent checkout attempts on limited inventory, the total reserved quantity should never exceed available inventory.
**Validates: Requirements 7.4**

### Property 20: Account Creation and Authentication
*For any* valid email and password combination, users should be able to create accounts and subsequently authenticate using those credentials.
**Validates: Requirements 8.1, 8.2**

### Property 21: User Data Persistence
*For any* user profile updates (addresses, preferences), the changes should be saved and retrievable in subsequent account views.
**Validates: Requirements 8.3, 8.4, 8.5**

## Error Handling

The system implements comprehensive error handling across all components:

### Inventory Management Errors
- **Store Unavailability**: When a store becomes unavailable, orders are automatically rerouted to the next nearest store with inventory
- **Inventory Conflicts**: Concurrent inventory access is managed through optimistic locking with retry mechanisms
- **Synchronization Failures**: Failed inventory updates trigger automatic retry with exponential backoff

### Order Processing Errors
- **Payment Failures**: Failed payments result in order cancellation with inventory reservation release
- **Store Rejection**: If a store cannot fulfill an order, the system automatically routes to alternative stores
- **Delivery Failures**: Delivery issues trigger user notifications with updated estimates and alternative options

### System Integration Errors
- **External Service Failures**: Circuit breaker patterns prevent cascade failures when external services (payment, delivery) are unavailable
- **Network Timeouts**: All external calls implement timeout handling with graceful degradation
- **Data Consistency**: Event sourcing ensures system state can be reconstructed even after partial failures

### User Experience Errors
- **Session Management**: Expired sessions are handled gracefully with automatic re-authentication prompts
- **Input Validation**: All user inputs are validated with clear error messages for invalid data
- **Concurrent Access**: Shopping cart conflicts are resolved through last-write-wins with user notification

## Testing Strategy

The testing approach combines unit testing for specific scenarios with property-based testing for comprehensive coverage:

### Unit Testing Focus
- **Integration Points**: Test connections between services and external systems
- **Edge Cases**: Handle boundary conditions like empty inventory, invalid addresses
- **Error Scenarios**: Verify proper error handling and recovery mechanisms
- **Specific Examples**: Test concrete user workflows and business scenarios

### Property-Based Testing Configuration
- **Framework**: Use Hypothesis (Python) or fast-check (TypeScript) for property-based testing
- **Test Iterations**: Minimum 100 iterations per property test to ensure comprehensive input coverage
- **Test Tagging**: Each property test tagged with format: **Feature: online-bookstore-platform, Property {number}: {property_text}**
- **Data Generation**: Custom generators for books, orders, inventory states, and user locations
- **Invariant Verification**: Focus on system invariants that must hold regardless of input

### Dual Testing Benefits
- **Unit tests** catch specific integration bugs and validate concrete business scenarios
- **Property tests** verify universal correctness properties across all possible inputs
- **Combined coverage** ensures both specific functionality and general system correctness
- **Regression prevention** through comprehensive test suites that catch both specific and general failures

### Test Environment Requirements
- **Isolated Test Data**: Each test uses independent data sets to prevent interference
- **Mock External Services**: Store and delivery services are mocked for consistent testing
- **Performance Benchmarks**: Load testing to verify system handles expected traffic volumes
- **End-to-End Scenarios**: Integration tests covering complete user journeys from search to delivery
