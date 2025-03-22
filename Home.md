## How Data Flows in Onion Architecture

### **Request from Client**
- A client sends an HTTP request to the **Presentation Layer** (e.g., Web API).

### **Presentation Layer**
- The **WebAPI** or **WebUI** receives the request and forwards it to the **Application Layer**.

### **Application Layer**
- The **Application Service** processes the request, using **DTOs** to transfer data.
- It calls the **Infrastructure Layer** for data access or external services.

### **Infrastructure Layer**
- The **Repository** interacts with the database to fetch or save data.
- External services (e.g., email, logging) are invoked if needed.

### **Core Layer**
- The **Domain Entities** and **Business Rules** are applied to ensure data integrity.

### **Response to Client**
- The processed data flows back through the layers to the **Presentation Layer**, which sends an HTTP response to the client.

---

## Example Workflow in Action

### **Scenario: Fetching a Product by ID**
1. **Client** sends a `GET` request to the **WebAPI** (Presentation Layer).
2. **WebAPI** calls the `ProductService` (Application Layer).
3. `ProductService` calls the `ProductRepository` (Infrastructure Layer) to fetch the product from the database.
4. `ProductRepository` returns the product data to `ProductService`.
5. `ProductService` applies business rules (Core Layer) and returns the product to the **WebAPI**.
6. **WebAPI** sends the product data as an HTTP response to the client.

---

## Workflow Diagram for Fetching a Product

```plaintext
+-------------------+       +-------------------+       +-------------------+
|   Client          |       |   WebAPI          |       |   ProductService  |
|   - Sends GET     | ----> |   - Receives      | ----> |   - Calls         |
|     Request       |       |     Request       |       |     Repository    |
+-------------------+       +-------------------+       +-------------------+
        |                           |                           |
        |                           |                           |
        v                           v                           v
+-------------------+       +-------------------+       +-------------------+
|   ProductRepository|       |   Database        |       |   Business Rules  |
|   - Fetches       | ----> |   - Returns       | ----> |   - Validates     |
|     Product       |       |     Product Data  |       |     Product Data  |
+-------------------+       +-------------------+       +-------------------+
        |                           |                           |
        |                           |                           |
        v                           v                           v
+-------------------+       +-------------------+       +-------------------+
|   ProductService  |       |   WebAPI          |       |   Client          |
|   - Returns       | ----> |   - Sends         | ----> |   - Receives      |
|     Product Data  |       |     Response      |       |     Response      |
+-------------------+       +-------------------+       +-------------------+