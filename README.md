# REST API Validation Suite (Postman)

An end-to-end REST API test automation suite built using **Postman** to validate **Authentication**, **User Management**, and **Product** modules. This project demonstrates automated status code checks, JSON schema validation, negative testing, and dynamic token chaining across requests.

---

## Tech Stack & Concepts Covered
* **Tool:** Postman (Collection Runner & Post-Response Scripting)
* **HTTP Methods:** `GET`, `POST`, `PUT`, `DELETE`
* **Key Techniques:** 
  * **Environment Variables:** Centralized `{{baseUrl}}` and `{{authToken}}` variables for easy environment switching.
  * **Request Chaining:** Automatically extracts the Bearer `accessToken` from the login response and passes it into subsequent authenticated requests.
  * **Automated Assertions:** JavaScript test scripts (`pm.test`) validating HTTP status codes, response payloads, and data types.

---

## Test Coverage Breakdown

### 1. Authentication Module
* **`POST` User Login (Valid):** Verifies `200 OK` status, confirms `accessToken` generation, and stores the token in `QA_Environment`.
* **`GET` Current User:** Uses the chained `Bearer {{authToken}}` header to verify authenticated user profile retrieval (`200 OK`).
* **`POST` Invalid Login (Negative Test):** Validates error handling by confirming the server rejects invalid credentials with `400 Bad Request`.

### 2. User Management Module
* **`GET` Fetch Single User:** Validates `200 OK` status and confirms the returned user ID matches the requested parameter.
* **`POST` Create New User:** Verifies `201 Created` status and confirms the response payload reflects the newly created user details.
* **`PUT` Update User:** Validates `200 OK` status and confirms user profile updates are saved accurately.

### 3. Product Module
* **`GET` Fetch All Products:** Verifies `200 OK` status and confirms the product list array is populated.
* **`POST` Add New Product:** Validates `201 Created` status and verifies the created product title.
* **`DELETE` Remove Product:** Verifies `200 OK` status and confirms the `isDeleted` flag returns `true`.

---

## How to Run This Suite Locally

1. **Download the files:** Download the `.json` collection and environment files from this repository (or clone the repo).
2. **Import into Postman:** Open Postman, click **Import**, and upload both the collection JSON file and `QA_Environment.postman_environment.json`.
3. **Select Environment:** In the top-right corner of Postman, switch the environment dropdown from *No Environment* to **`QA_Environment`**.
4. **Execute Tests:** Click the three dots (`...`) next to **REST API Validation Suite**, select **Run collection**, and click **Run** to execute all automated assertions.

---

## Author
**Neharika Tirupati Kshirsagar**  
Software Tester / QA Engineer  
[LinkedIn](https://linkedin.com) | [GitHub](https://github.com)
