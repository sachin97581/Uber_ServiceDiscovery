# UberServiceDiscovery

## Overview

UberServiceDiscovery is a Spring Boot application that acts as a **Service Discovery Server** using Netflix Eureka. In a microservices architecture, service discovery is essential for dynamic registration and lookup of services, enabling seamless communication between distributed components.

This project provides a central registry where microservices can register themselves and discover other services without hard-coded network locations.

## What is Service Discovery?

Service Discovery is a mechanism that allows microservices to find and communicate with each other dynamically. Instead of manually configuring service addresses, each service registers itself with a central registry (Eureka Server), and other services query this registry to locate them.

## Why Use Eureka?

- **Dynamic Service Registration:** Services can register and deregister themselves at runtime.
- **Load Balancing:** Eureka provides basic load balancing by returning multiple instances of a service.
- **Fault Tolerance:** If a service instance goes down, Eureka automatically removes it from the registry.
- **Decoupling:** Services do not need to know the exact location of other services, reducing configuration complexity.

## How It Works

1. **Eureka Server Setup:**  
   This project sets up a Eureka Server using Spring Boot and the `spring-cloud-starter-netflix-eureka-server` dependency.

2. **Service Registration:**  
   Microservices (Eureka clients) register themselves with the Eureka Server at startup.

3. **Service Discovery:**  
   Other microservices query the Eureka Server to discover registered services and their network locations.

## Project Structure

- `UberServiceDiscoveryApplication.java`: Main class to bootstrap the Eureka Server.
- `application.yml`: Configuration file for Spring Boot and Eureka settings.
- `build.gradle`: Gradle build configuration with dependencies for Spring Boot and Eureka.

## Configuration Highlights

- **Server Port:** Runs on port `8761` (default for Eureka).
- **Eureka Client Disabled:** The server itself does not register as a client (`register-with-eureka: false`).
- **Hostname:** Configured as `my-registry`.

## Getting Started

### Prerequisites

- Java 21
- Gradle
- Internet access to download dependencies

### Running the Server

1. Clone the repository.
2. Run `./gradlew bootRun` or start the application from your IDE.
3. Access the Eureka dashboard at [http://localhost:8761](http://localhost:8761).

### Registering Microservices

- Configure your microservices to point to this Eureka Server (`http://my-registry:8761/eureka`).
- Add the Eureka client dependency to your microservices.

## Use Cases

- Centralized service registry for microservices.
- Enables dynamic scaling and failover.
- Simplifies inter-service communication in distributed systems.

## License

This project is for educational purposes.