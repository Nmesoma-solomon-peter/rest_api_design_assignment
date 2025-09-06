# InventoryPro - REST API Architecture Design

## Executive Summary

This document presents the complete REST API architecture design for InventoryPro, an inventory management system tailored for African retail businesses. It follows REST architectural principles to provide intuitive,  and maintainable endpoints for managing products, categories, suppliers, stores, and inventory operations across multiple locations.

It is meant to priotize business needs over technical complexity, and to ensure that the API can support both web and mobile applications. 

## Business Domain Analysis

### Primary Business Entities

After analyzing inventory management domain for African retail businesses,
Here are the core entities I identified that requires API representation:

1. **Products** - This is the main entity that represents items that are sold in stores
2. **Categories** - This is the product classification system used for grouping, organization and filtering
3. **Stores** - Physical locations where inventory is managed
4. **Suppliers** - These are other entities that provide products to the store or Business
5. **Inventory** - This is the Stock record and product information specific to a particular location or store
6. **Stock Movements** - Records for every inventory changes / Transaction

### Key relationships between entities

- **Products <-> Categories**: Many-to-many relationship (a product may be linked with several categories, and a category can contain multiple products).
- **Products <-> Inventory**: One-to-many relationship (products can exist in many stores)
- **Products <-> Suppliers**: Many-to-one relationship (each product is tied to one main supplier)
- **Inventory <-> Stock Movements**: One-to-many relationship
- **Stores <-> Inventory**: One-to-many relationship (one store can contain multiple inventory items)

### Critical Business Operations

The API shall support:
- Management of the product catalog with support for multiple categories
- Automatic alerts for items running low in stock
- Logging of inventory adjustments and movements
- Monitoring of stock quantities in real time
- Tools for searching and filtering resources
- Tracking of inventory across different store locations
- Handling of supplier associations and records
- Bulk operation features to improve efficiency

### Data Attributes Analysis

Each entity requires specific attributes to support African retail business needs:

- Support for localization across diverse African markets
- Multi-currency management to accommodate various African currencies
- SKU and barcode control for accurate product identification
- Tiered pricing structures tailored to different customer segments
- Supplier details including localized contact and address information
- Store location records enhanced with GPS data for optimized deliveries

## Resource Architecture Design
### 1. Products

**Description**: This is the central entity representing sellable items in the inventory system.

**Attributes**:
- `id` (string, UUID) - Unique identifier
- `name` (string, required) - Product name
- `description` (string, optional) - Detailed description of the product (this can be optional)
- `barcode` (string, optional) - A barcode for the product to facilitate sells (this can be optional too)
- `sku` (string, required, unique) - Stock Keeping Unit (This is required because we have to track how many of the product we have in stock)
- `unit_price` (decimal, required) - Base unit price
- `currency` (string, required) - We have to include the currency code or symbol for instace "NGN", "RWF", "GHC" etc
- `unit_of_measure` (string, required) - Unit type (piece, kg, liter, etc.)
- `weight` (decimal, optional) - Product weight may be specified
- `dimensions` (object, optional) - Length, width, height and other dimensions if applicable.
- `is_active` (boolean, default: true) - Product availability status
- `created_at` (datetime) - Date when the product was created on the system.
- `updated_at` (datetime) - Date when the product was updated or modified.

**Relationships**:
- A Product Belongs to one primary supplier
- it Has inventory records in multiple stores
- It Can also belong to multiple categories

**Business Rules**:
- Unit price must be positive
- SKU must be unique across all products
- Product cannot be deleted if it has inventory records
- Currency must be valid African currency code

### 2. Categories

**Description**: classification system for organizing the products.

**Attributes**:
- `id` (string, UUID) - Unique identifier
- `name` (string, required) - The Category name
- `description` (string, optional) - Detailed description of the product (this can be optional)
- `parent_id` (string, optional) - Parent category for hierarchy
- `level` (integer, required) - Hierarchy level (0 for root categories)
- `is_active` (boolean, default: true) - To check if the Category is still available
- `created_at` (datetime) - Timestamp when the category was created on the system.
- `updated_at` (datetime) - Last modification timestamp

**Relationships**:
- Can have multiple products
- Can have multiple sub categories
- Belongs to one parent category (except root categories)

**Business Rules**:
- Category name must be unique within the same parent level
- Cannot delete category with child categories
- Cannot delete category with associated products

### 3. Suppliers Resource

**Description**: External entities that provide products to the business.

**Attributes**:
- `id` (string, UUID) - Unique identifier
- `name` (string, required) - Supplier company name
- `contact_person` (string, required) - Primary contact person
- `email` (string, required) - Contact email
- `phone` (string, required) - Contact phone number
- `address` (object, required) - Street, city, state, country, postal_code etc of the supplier
- `tax_id` (string, optional) - Tax identification number
- `is_active` (boolean, default: true) - Supplier status
- `created_at` (datetime) - Timestamp when the supplier was created on the system.
- `updated_at` (datetime) - Last modification timestamp.

**Relationships**:
- A Category May have many products
- Can also have multiple stock movements

**Business Rules**:
- Email must be unique across all suppliers
- Cannot delete supplier with associated products
- Phone number must be valid format

### 4. Stores

**Description**: Physical locations where inventory and products are managed and sold.

**Attributes**:
- `id` (string, UUID) - Unique identifier
- `name` (string, required) - Store name
- `code` (string, required, unique) - Store identifier code
- `address` (object, required) - Street, city, state, country, postal_code
- `coordinates` (object, optional) - Latitude and longitude
- `phone` (string, optional) - Store phone number
- `manager_name` (string, optional) - Store manager name
- `is_active` (boolean, default: true) - Store status
- `created_at` (datetime) - Creation timestamp
- `updated_at` (datetime) - Last modification timestamp

**Relationships**:
- Has many inventory records
- Can have multiple stock movements

**Business Rules**:
- Store code must be unique
- Coordinates must be valid if provided
- Cannot delete store with inventory records

### 5. Inventory Resource

**Description**: Stock level information for products at specific store locations.

**Attributes**:
- `id` (string, UUID) - Unique identifier
- `product_id` (string, required) - Reference to product
- `store_id` (string, required) - Reference to store
- `quantity_on_hand` (integer, required) - Current stock quantity
- `quantity_reserved` (integer, default: 0) - Reserved quantity
- `quantity_available` (integer, computed) - Available quantity (on_hand - reserved)
- `reorder_point` (integer, optional) - Minimum stock level for reordering
- `reorder_quantity` (integer, optional) - Suggested reorder amount
- `last_restocked` (datetime, optional) - Last restock date
- `created_at` (datetime) - Creation timestamp
- `updated_at` (datetime) - Last modification timestamp

**Relationships**:
- Belongs to one product
- Belongs to one store
- Has many stock movements

**Business Rules**:
- Quantity on hand cannot be negative
- Quantity reserved cannot exceed quantity on hand
- Combination of product_id and store_id must be unique

### 6. Stock Movements Resource

**Description**: Audit trail of all inventory changes and transactions.

**Attributes**:
- `id` (string, UUID) - Unique identifier
- `inventory_id` (string, required) - Reference to inventory record
- `movement_type` (string, required) - Type: "in", "out", "adjustment", "transfer"
- `quantity_change` (integer, required) - Positive or negative quantity change
- `quantity_before` (integer, required) - Stock level before movement
- `quantity_after` (integer, required) - Stock level after movement
- `reason` (string, optional) - Reason for movement
- `reference_number` (string, optional) - External reference (PO, invoice, etc.)
- `performed_by` (string, required) - User who performed the movement
- `created_at` (datetime) - Creation timestamp

**Relationships**:
- Belongs to one inventory record

**Business Rules**:
- Movement type must be valid enum value
- Quantity adjustments or changes cannot be zero
- The resulting quantity must equal the previous quantity plus the change applied

## Endpoint Documentation

### Products Endpoints

| Resource | Operation | HTTP Method | URI | Request Body | Success Response | Error Responses |
|----------|-----------|-------------|-----|--------------|------------------|-----------------|
| Products | Create | POST | `/api/v1/products` | `{"name": "Samsung Galaxy S23", "description": "Latest smartphone", "sku": "SAM-GAL-S23-128", "barcode": "1234567890123", "unit_price": 899.99, "currency": "NGN", "unit_of_measure": "piece", "weight": 0.168, "dimensions": {"length": 15.0, "width": 7.0, "height": 0.8}}` | 201: Created product | 400: Bad Request, 409: Conflict (duplicate SKU) |
| Products | Update | PUT | `/api/v1/products/{id}` | `{"name": "Samsung Galaxy S23", "description": "Latest smartphone", "sku": "SAM-GAL-S23-128", "barcode": "1234567890123", "unit_price": 899.99, "currency": "NGN", "unit_of_measure": "piece", "weight": 0.168, "dimensions": {"length": 15.0, "width": 7.0, "height": 0.8}, "is_active": true}` | 200: Updated product | 404: Not Found, 400: Bad Request |
| Products | List | GET | `/api/v1/products` | - | 200: Array of products | 400: Bad Request, 500: Internal Server Error |
| Products | Get | GET | `/api/v1/products/{id}` | - | 200: Product object | 404: Not Found, 400: Bad Request |
| Products | Partial Update | PATCH | `/api/v1/products/{id}` | `{"unit_price": 799.99, "is_active": false}` | 200: Updated product | 404: Not Found, 400: Bad Request |
| Products | Delete | DELETE | `/api/v1/products/{id}` | - | 204: No Content | 404: Not Found, 409: Conflict (has inventory) |

### Categories Endpoints

| Resource | Operation | HTTP Method | URI | Request Body | Success Response | Error Responses |
|----------|-----------|-------------|-----|--------------|------------------|-----------------|
| Categories | Create | POST | `/api/v1/categories` | `{"name": "Electronics", "description": "Electronic devices and accessories", "parent_id": null, "level": 0}` | 201: Created category | 400: Bad Request, 409: Conflict (duplicate name) |
| Categories | List | GET | `/api/v1/categories` | - | 200: Array of categories | 400: Bad Request, 500: Internal Server Error |
| Categories | Get | GET | `/api/v1/categories/{id}` | - | 200: Category object | 404: Not Found, 400: Bad Request |
| Categories | Update | PUT | `/api/v1/categories/{id}` | `{"name": "Electronics", "description": "Electronic devices and accessories", "parent_id": null, "level": 0, "is_active": true}` | 200: Updated category | 404: Not Found, 400: Bad Request |
| Categories | Partial Update | PATCH | `/api/v1/categories/{id}` | `{"description": "Updated description", "is_active": false}` | 200: Updated category | 404: Not Found, 400: Bad Request |
| Categories | Delete | DELETE | `/api/v1/categories/{id}` | - | 204: No Content | 404: Not Found, 409: Conflict (has children/products) |

### Suppliers Endpoints

| Resource | Operation | HTTP Method | URI | Request Body | Success Response | Error Responses |
|----------|-----------|-------------|-----|--------------|------------------|-----------------|
| Suppliers | List | GET | `/api/v1/suppliers` | - | 200: Array of suppliers | 400: Bad Request, 500: Internal Server Error |
| Suppliers | Get | GET | `/api/v1/suppliers/{id}` | - | 200: Supplier object | 404: Not Found, 400: Bad Request |
| Suppliers | Create | POST | `/api/v1/suppliers` | `{"name": "Tech Solutions Ltd", "contact_person": "John Doe", "email": "john@techsolutions.com", "phone": "+234-801-234-5678", "address": {"street": "123 Victoria Island", "city": "Lagos", "state": "Lagos", "country": "Nigeria", "postal_code": "101241"}, "tax_id": "NG-123456789", "payment_terms": "Net 30"}` | 201: Created supplier | 400: Bad Request, 409: Conflict (duplicate email) |
| Suppliers | Update | PUT | `/api/v1/suppliers/{id}` | `{"name": "Tech Solutions Ltd", "contact_person": "John Doe", "email": "john@techsolutions.com", "phone": "+234-801-234-5678", "address": {"street": "123 Victoria Island", "city": "Lagos", "state": "Lagos", "country": "Nigeria", "postal_code": "101241"}, "tax_id": "NG-123456789", "payment_terms": "Net 30", "is_active": true}` | 200: Updated supplier | 404: Not Found, 400: Bad Request |
| Suppliers | Partial Update | PATCH | `/api/v1/suppliers/{id}` | `{"phone": "+234-801-234-9999", "payment_terms": "Net 15"}` | 200: Updated supplier | 404: Not Found, 400: Bad Request |
| Suppliers | Delete | DELETE | `/api/v1/suppliers/{id}` | - | 204: No Content | 404: Not Found, 409: Conflict (has products) |

### Stores Endpoints

| Resource | Operation | HTTP Method | URI | Request Body | Success Response | Error Responses |
|----------|-----------|-------------|-----|--------------|------------------|-----------------|
| Stores | List | GET | `/api/v1/stores` | - | 200: Array of stores | 400: Bad Request, 500: Internal Server Error |
| Stores | Get | GET | `/api/v1/stores/{id}` | - | 200: Store object | 404: Not Found, 400: Bad Request |
| Stores | Create | POST | `/api/v1/stores` | `{"name": "Lagos Main Store", "code": "LAG-001", "address": {"street": "456 Broad Street", "city": "Lagos", "state": "Lagos", "country": "Nigeria", "postal_code": "101241"}, "coordinates": {"latitude": 6.5244, "longitude": 3.3792}, "phone": "+234-1-234-5678", "manager_name": "Sarah Johnson"}` | 201: Created store | 400: Bad Request, 409: Conflict (duplicate code) |
| Stores | Update | PUT | `/api/v1/stores/{id}` | `{"name": "Lagos Main Store", "code": "LAG-001", "address": {"street": "456 Broad Street", "city": "Lagos", "state": "Lagos", "country": "Nigeria", "postal_code": "101241"}, "coordinates": {"latitude": 6.5244, "longitude": 3.3792}, "phone": "+234-1-234-5678", "manager_name": "Sarah Johnson", "is_active": true}` | 200: Updated store | 404: Not Found, 400: Bad Request |
| Stores | Partial Update | PATCH | `/api/v1/stores/{id}` | `{"phone": "+234-1-234-9999", "manager_name": "Michael Brown"}` | 200: Updated store | 404: Not Found, 400: Bad Request |
| Stores | Delete | DELETE | `/api/v1/stores/{id}` | - | 204: No Content | 404: Not Found, 409: Conflict (has inventory) |

### Inventory Endpoints

| Resource | Operation | HTTP Method | URI | Request Body | Success Response | Error Responses |
|----------|-----------|-------------|-----|--------------|------------------|-----------------|
| Inventory | List | GET | `/api/v1/inventory` | - | 200: Array of inventory records | 400: Bad Request, 500: Internal Server Error |
| Inventory | Get | GET | `/api/v1/inventory/{id}` | - | 200: Inventory object | 404: Not Found, 400: Bad Request |
| Inventory | Create | POST | `/api/v1/inventory` | `{"product_id": "uuid-product-123", "store_id": "uuid-store-456", "quantity_on_hand": 100, "quantity_reserved": 5, "reorder_point": 20, "reorder_quantity": 50}` | 201: Created inventory | 400: Bad Request, 409: Conflict (duplicate product-store) |
| Inventory | Update | PUT | `/api/v1/inventory/{id}` | `{"product_id": "uuid-product-123", "store_id": "uuid-store-456", "quantity_on_hand": 100, "quantity_reserved": 5, "reorder_point": 20, "reorder_quantity": 50, "last_restocked": "2024-01-15T10:30:00Z"}` | 200: Updated inventory | 404: Not Found, 400: Bad Request |
| Inventory | Partial Update | PATCH | `/api/v1/inventory/{id}` | `{"quantity_on_hand": 150, "reorder_point": 25}` | 200: Updated inventory | 404: Not Found, 400: Bad Request |
| Inventory | Delete | DELETE | `/api/v1/inventory/{id}` | - | 204: No Content | 404: Not Found, 409: Conflict (has movements) |

### Stock Movements Endpoints

| Resource | Operation | HTTP Method | URI | Request Body | Success Response | Error Responses |
|----------|-----------|-------------|-----|--------------|------------------|-----------------|
| Stock Movements | List | GET | `/api/v1/stock-movements` | - | 200: Array of movements | 400: Bad Request, 500: Internal Server Error |
| Stock Movements | Get | GET | `/api/v1/stock-movements/{id}` | - | 200: Movement object | 404: Not Found, 400: Bad Request |
| Stock Movements | Create | POST | `/api/v1/stock-movements` | `{"inventory_id": "uuid-inventory-789", "movement_type": "in", "quantity_change": 50, "quantity_before": 100, "quantity_after": 150, "reason": "Stock replenishment", "reference_number": "PO-2024-001", "performed_by": "user-123"}` | 201: Created movement | 400: Bad Request, 422: Unprocessable Entity |

## Advanced API Features

### Association Endpoints

| Feature | HTTP Method | URI | Description | Success Response | Error Responses |
|---------|-------------|-----|-------------|------------------|-----------------|
| Products by Category | GET | `/api/v1/categories/{id}/products` | Get all products in a category | 200: Array of products | 404: Not Found |
| Products by Supplier | GET | `/api/v1/suppliers/{id}/products` | Get all products from a supplier | 200: Array of products | 404: Not Found |
| Inventory by Store | GET | `/api/v1/stores/{id}/inventory` | Get all inventory for a store | 200: Array of inventory | 404: Not Found |
| Inventory by Product | GET | `/api/v1/products/{id}/inventory` | Get all inventory records for a product | 200: Array of inventory | 404: Not Found |
| Stock Movements by Inventory | GET | `/api/v1/inventory/{id}/movements` | Get all movements for inventory | 200: Array of movements | 404: Not Found |

### Bulk Operations

| Feature | HTTP Method | URI | Request Body | Description | Success Response | Error Responses |
|---------|-------------|-----|--------------|-------------|------------------|-----------------|
| Bulk Product Create | POST | `/api/v1/products/bulk` | Array of product objects | Create multiple products | 201: Array of created products | 400: Bad Request, 422: Partial success |
| Bulk Inventory Update | PATCH | `/api/v1/inventory/bulk` | Array of inventory updates | Update multiple inventory records | 200: Array of updated inventory | 400: Bad Request, 422: Partial success |
| Bulk Stock Movement | POST | `/api/v1/stock-movements/bulk` | Array of movement objects | Record multiple stock movements | 201: Array of created movements | 400: Bad Request, 422: Partial success |

### Search and Filtering

| Feature | HTTP Method | URI | Query Parameters | Description | Success Response | Error Responses |
|---------|-------------|-----|------------------|-------------|------------------|-----------------|
| Product Search | GET | `/api/v1/products/search` | `q`, `category`, `supplier`, `min_price`, `max_price` | Search products with filters | 200: Array of products | 400: Bad Request |
| Low Stock Alert | GET | `/api/v1/inventory/low-stock` | `store_id`, `threshold` | Get inventory below threshold | 200: Array of inventory | 400: Bad Request |
| Inventory Report | GET | `/api/v1/inventory/report` | `store_id`, `product_id`, `date_from`, `date_to` | Generate inventory report | 200: Report object | 400: Bad Request |

### Domain-Specific Operations

| Feature | HTTP Method | URI | Request Body | Description | Success Response | Error Responses |
|---------|-------------|-----|--------------|-------------|------------------|-----------------|
| Stock Transfer | POST | `/api/v1/inventory/transfer` | Transfer object (from_store, to_store, product_id, quantity) | Transfer stock between stores | 201: Transfer record | 400: Bad Request, 422: Insufficient stock |
| Stock Adjustment | POST | `/api/v1/inventory/adjust` | Adjustment object (inventory_id, quantity_change, reason) | Adjust stock levels | 201: Adjustment record | 400: Bad Request, 422: Invalid adjustment |
| Reorder Suggestions | GET | `/api/v1/inventory/reorder-suggestions` | `store_id` | Get products that need reordering | 200: Array of suggestions | 400: Bad Request |

## Design Rationale

### REST Compliance Decisions

1. **Resource-Based URLs**: All endpoints follow the pattern `/api/v1/{resource}` to clearly identify the resource being manipulated.

2. **HTTP Method Semantics**: 
   - GET for retrieval operations
   - POST for creation operations
   - PUT for complete updates
   - PATCH for partial updates
   - DELETE for removal operations

3. **Status Code Usage**:
   - 200 for successful GET, PUT, PATCH operations
   - 201 for successful POST operations
   - 204 for successful DELETE operations
   - 400 for client errors
   - 404 for resource not found
   - 409 for conflict situations
   - 422 for validation errors
   - 500 for server errors


## AI and other resource Usage Statement
This document was cleary done based on research, from various online resources including youtube videos, github documentation etc.

on the ai aspect, I used ai firstly to undestand the assignment requirements, I already understood the assignment about 70% however ai helped me comprehend the rest.
sample of prompt used : "Go through this and explain it in details, I want to understand what I am meant to do.
response sample: document
ChatGPT said:
Got it 👍 Let me break this assignment down for you into simple steps and then I’ll give you a roadmap you can follow to complete it effectively.

🔎 What the Assignment Really Wants

You are acting as an API Architect for InventoryPro, an inventory management system.
Your job is to design (not code) a complete REST API specification that:

Identifies the resources (things the system needs to track, like products, suppliers, etc.).

Designs those resources with attributes and relationships.

Creates endpoint specifications for all CRUD operations.

Adds advanced features like filtering, searching, and bulk operations.

Explains your design decisions in a professional Markdown document.

🛠️ Assignment Breakdown by Tasks
Task 1: Business Domain Analysis

Goal: Understand the business and identify resources.

What to do:

List the main entities (e.g., Products, Categories, Suppliers, Stores, Stock Levels).

Define relationships (e.g., a Product belongs to a Category, a Supplier provides Products).

Identify key operations (e.g., adding a new product, checking stock levels, updating supplier info).

List important attributes for each entity (e.g., product → name, price, SKU, category_id).

Deliverable: A written explanation of how and why you chose your resources.

Task 2: Resource Architecture Design

Goal: Fully define each resource.

What to do for each resource:

Description & purpose (e.g., Product: Represents an item sold in inventory).

Attributes with data types (e.g., name: string, price: float).

Relationships (one-to-many, many-to-many).

Business rules (e.g., stock quantity can’t be negative).

Requirements: At least 4 distinct resources, mapped with real-world relationships.

Task 3: Endpoint Specification

Goal: Document CRUD endpoints for each resource.

What to do: Create a table like this:

Resource	Operation	HTTP Method	URI	Request Body	Success Response	Error Response
Product	Create	POST	/products	{ "name": "Laptop", "price": 1200 }	201 Created + product data	400 Bad Request

Include:

All CRUD (Create, Read, Update, Delete).

Status codes (200, 201, 400, 404, 500, etc.).

Query parameters for filtering (e.g., GET /products?category=electronics&page=2).

Task 4: Advanced API Features

Goal: Add extra functionality beyond CRUD.

Examples:

Get products by category (GET /categories/{id}/products).

Bulk operations (e.g., update stock levels for multiple products).

Searching (GET /products?search=laptop).

Any business-specific operation (e.g., check low-stock alerts).

Final Document Structure (REST_API_DESIGN.md)

Executive Summary – short overview of your design approach.

Business Domain Analysis – results of Task 1.

Resource Specifications – detailed write-up from Task 2.

Endpoint Documentation – tables from Task 3.

Advanced Features – Task 4 endpoints.

Design Rationale – why you made key choices.

🗺️ Roadmap to Complete This Assignment

Here’s a step-by-step way to tackle it:

Research (1–2 hrs)

Look at examples of existing inventory management APIs (like Shopify, Odoo, or Vend).

Review REST best practices (naming conventions, status codes).

Task 1 – Domain Analysis (2–3 hrs)

Identify resources (Products, Categories, Suppliers, Stores, Stock Levels).

Write 1–2 paragraphs explaining why each resource is important.

Define relationships (draw a quick diagram if helpful).

Task 2 – Resource Design (3–4 hrs)

For each resource: list attributes, data types, relationships, and rules.

Write it cleanly in Markdown format.

Task 3 – Endpoints (4–5 hrs)

For each resource, create CRUD tables.

Add request/response examples.

Add status codes and errors.

Task 4 – Advanced Features (2–3 hrs)

Think of real-world inventory needs.

Add endpoints for filtering, searching, associations, bulk updates.

Final Write-Up (2 hrs)

Add Executive Summary + Design Rationale.

Proofread and format in Markdown.

⏱️ Estimated Total Time: ~14–18 hours (spread across a few days).


