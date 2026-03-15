# Job Post Management System (Spring Data REST API)

A RESTful Job Post Management System developed using Spring Boot and Spring Data REST. This application automatically exposes REST APIs for managing job postings stored in a database without writing explicit controller classes.

The project demonstrates how to build a backend service using Spring Data REST with JPA, allowing automatic CRUD API generation for database entities and testing APIs using Postman or a browser.

# Features

Add new job postings

Retrieve all job posts from the database

Retrieve a job post by ID

Update existing job post details

Delete a job post

Search job posts using keywords

Automatic REST API generation using Spring Data REST

Easy integration with frontend applications

# Tech Stack

Backend: Spring Boot

Framework: Spring Data REST

ORM Framework: Spring Data JPA

Language: Java

Database: MySQL / PostgreSQL / H2

API Testing: Postman / Browser

Build Tool: Maven

# Project Structure

src/main/java
├── model # Entity classes (JobPost)
├── repo # JPA Repository interfaces
└── SpringdataRestApplication # Main Spring Boot application

# API Endpoints

Spring Data REST automatically exposes APIs based on repository interfaces.

Job Post APIs

GET /jobRepos
Fetch all job posts

GET /jobRepos/{id}
Fetch job post by ID

POST /jobRepos
Add a new job post

PUT /jobRepos/{id}
Update job post details

DELETE /jobRepos/{id}
Delete a job post

Search API

GET /jobRepos/search/findByPostProfileContainingOrPostDescContaining

This API allows searching job posts based on keywords in profile or description.

Example:

GET /jobRepos/search/findByPostProfileContainingOrPostDescContaining?Keyword=java&keyword=java

Example Request

POST /jobRepos

Request Body (JSON)

{
  "postProfile": "Java Developer",
  "postDesc": "Must have experience in Spring Boot and REST APIs",
  "reqExperience": 3,
  "postTechStack": [
    "Java",
    "Spring Boot",
    "Hibernate",
    "REST API"
  ]
}
# How to Run the Project

Clone the repository

git clone https://github.com/your-username/jobpost-management-system.git

Navigate to the project directory

cd jobpost-management-system

Configure the database in application.properties

# Example configuration:

spring.datasource.url=jdbc:mysql://localhost:3306/jobpost_db
spring.datasource.username=root
spring.datasource.password=root

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

Run the application

mvn spring-boot:run

The server will start at

http://localhost:8080
API Testing

# All APIs can be tested using Postman or a browser.

Example request:

GET /jobRepos

This will return all job posts stored in the database.

# Future Improvements

Add frontend using React

Implement authentication and authorization

Add pagination and sorting for job posts

Add advanced job search filters

Improve validation and error handling
