# User Management API

Spring Boot REST API for managing users.

## Features
- Create User
- Get All Users
- Get User by ID
- Update User
- Delete User

## Tech Stack
- Java 17
- Spring Boot
- MySQL
- Maven

## Run Instructions

1. Create MySQL database:
   CREATE DATABASE userdb;

2. Update application.properties with your MySQL username/password

3. Run:
   mvn spring-boot:run

## API Endpoints

POST /api/users
GET /api/users
GET /api/users/{id}
PUT /api/users/{id}
DELETE /api/users/{id}
