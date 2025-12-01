# Product-API

# 📦 Produtos API — Spring Boot Study Project

This project is my **first Spring Boot application**, created with the goal of **learning, practicing, and improving my backend development skills**.

It is a simple REST API for managing products, built using **Spring Boot**, **Spring Data JPA**, and a relational database.  
The API supports basic CRUD operations and follows a clean and beginner-friendly structure.

---

## 🚀 Features

- Create a new product  
- Get a product by ID  
- Search products by name  
- Update a product  
- Delete a product  
- Store product data using JPA and a database

---

## 🧱 Project Structure

src/main/java/com/example/produtosapi
│
├── controller/ProdutoController.java
├── model/Produto.java
└── repository/ProdutoRepository.java

markdown
Copiar código

---

## 📘 Code Overview

### ▶️ Controller — `ProdutoController`

Handles all endpoints under `/produtos`.

**Endpoints included:**

- `GET /produtos/{id}` — returns a product by its ID  
- `GET /produtos?nome=XYZ` — searches products by name  
- `POST /produtos` — creates a new product (UUID generated automatically)  
- `PUT /produtos/{id}` — updates an existing product  
- `DELETE /produtos/{id}` — deletes a product  

The controller uses dependency injection to receive the repository:

```java
public ProdutoController(ProdutoRepository produtoRepository) {
    this.produtoRepository = produtoRepository;
}
```

## 🏗 Entity — `Produto`

Represents the `produto` table in the database.

### Fields
- **id** → String (UUID)  
- **nome** → Product name  
- **descricao** → Product description  
- **preco** → Price  

Mapped with JPA annotations → `@Entity`, `@Table`, `@Column`.

---

## 🗂 Repository — `ProdutoRepository`

Extends → `JpaRepository<Produto, String>`  
This provides automatic CRUD operations without writing SQL.

### Custom Query
```java
List<Produto> findByNome(String nome);
