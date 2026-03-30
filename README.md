# Customer Orders API – Automated Testing with AI

## Overview

This project was developed as part of the **Automated Testing with AI Assignment**.
The objective of this project is to demonstrate how **automated testing techniques and AI-assisted tools** can be used to test a Spring Boot REST API.

The application manages **Customers and Orders** and includes multiple levels of automated tests aligned with the **testing pyramid**.

---

## Technologies Used

* Java 17
* Spring Boot
* Maven
* H2 In-Memory Database
* JUnit 5
* Mockito
* Karate (API Testing)
* Git & GitHub

---

## Application Description

The system exposes REST endpoints for managing:

* **Customers**
* **Orders**

Customers can create and manage orders through the API.
The project follows a **layered architecture** including:

* Controller Layer
* Service Layer
* Repository Layer
* DTOs and Mappers
* Global Exception Handling

---

## Testing Strategy

The testing approach follows the **Test Pyramid**, ensuring proper coverage at different levels.

### Unit Testing

* Service layer tested using **JUnit 5**
* Dependencies mocked using **Mockito**
* Focus on business logic validation

### Integration Testing

* Controller endpoints tested with **Spring Boot Test**
* Ensures correct interaction between layers
* Uses **H2 in-memory database**

### API Testing

* End-to-end API testing performed using **Karate**
* Validates request/response structure and HTTP status codes

---

## AI Assistance in Testing

AI tools were used to assist with:

* Generating test case ideas
* Structuring unit tests
* Improving test coverage
* Reviewing and refining test logic

All generated outputs were **reviewed and adapted** to ensure correctness and relevance to the application.

---
## Project Goal

The main goal of this project is to demonstrate:

* Practical implementation of **automated testing**
* Use of **AI-assisted development tools**
* Ensuring **reliable and maintainable software testing practices**

---
