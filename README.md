# Spring Playground

A Spring Boot learning project for exploring and experimenting with Spring Framework features.

## Overview

This is a demo Spring Boot application created for learning and practicing Spring concepts. It uses Spring Boot 3.5.9 with Java 17.

## Prerequisites

- Java 17 or higher
- Maven 3.x

## Getting Started

### Build the Project

```bash
./mvnw clean install
```

### Run the Application

```bash
./mvnw spring-boot:run
```

Or run the JAR directly:

```bash
java -jar target/spring-playground-0.0.1-SNAPSHOT.jar
```

## Project Structure

```
spring-playground/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/learn/spring_playground/
│   │   │       └── SpringPlaygroundApplication.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
│       └── java/
│           └── com/learn/spring_playground/
│               └── SpringPlaygroundApplicationTests.java
├── pom.xml
└── README.md
```

## Technologies Used

- **Spring Boot 3.5.9** - Application framework
- **Java 17** - Programming language
- **Maven** - Build and dependency management
- **Spring Boot Starter Test** - Testing framework

## Development

This project is set up as a playground for learning Spring Boot concepts. Feel free to add controllers, services, repositories, and other Spring components as you explore the framework.

## Testing

Run tests using:

```bash
./mvnw test
```

## License

This project is for educational purposes.
