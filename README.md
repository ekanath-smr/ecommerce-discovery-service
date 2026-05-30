# Ecommerce Service Discovery

A centralized service discovery server built using Spring Cloud Netflix Eureka. This service enables dynamic registration and discovery of microservices, eliminating hardcoded service endpoints and supporting scalable, load-balanced communication within the e-commerce ecosystem.

## Features

* Service registration and discovery using Netflix Eureka
* Dynamic lookup of microservice instances
* Supports client-side load balancing
* Eliminates hardcoded service URLs
* Enables scalable microservice architecture
* Centralized service registry for all microservices

## Technology Stack

* Java 21
* Spring Boot
* Spring Cloud Netflix Eureka
* Maven

## Architecture

```text
                              +----------------+
                              |     Client     |
                              +--------+-------+
                                       |
                                       v
                              +----------------+
                              |   API Gateway  |
                              +--------+-------+
                                       |
     -----------------------------------------------------------------
     |                |                |               |             |
     v                v                v               v             v
+------------+ +------------+ +------------+ +------------+ +------------+
| Product    | | Inventory  | | Cart       | | Order      | | Auth       |
| Service    | | Service    | | Service    | | Service    | | Service    |
+-----+------+ +-----+------+ +-----+------+ +-----+------+ +-----+------+
      \              |              |              |              /
       \             |              |              |             /
        \            |              |              |            /
         \           |              |              |           /
          \          |              |              |          /
           \         |              |              |         /
            \        |              |              |        /
             \       |              |              |       /
              \      |              |              |      /
               \     |              |              |     /
                \    |              |              |    /
                 \   |              |              |   /
                  \  |              |              |  /
                   \ |              |              | /
                    \|              |              |/
              +----------------------------------------+
              |     Eureka Discovery Server            |
              |  Service Registration & Discovery      |
              +----------------------------------------+
```

### Registered Microservices

* Product Service – Product catalog and product management
* Inventory Service – Stock tracking and inventory management
* Cart Service – Shopping cart operations
* Order Service – Order creation and processing
* Auth Service – Authentication and authorization
* API Gateway – Centralized entry point for all client requests
* Eureka Discovery Server – Dynamic service registration and discovery


## Getting Started

### Prerequisites

* Java 21 or higher
* Maven 3.9+
* Git

### Clone Repository

```bash
git clone <repository-url>
cd ecommerce-discovery-service
```

### Build Project

```bash
mvn clean install
```

### Run Application

```bash
mvn spring-boot:run
```

or

```bash
java -jar target/ecommerce-discovery-service.jar
```

## Configuration

```properties
spring.application.name=ecommerce-discovery-service

server.port=8761

eureka.client.register-with-eureka=false
eureka.client.fetch-registry=false
```

## Eureka Dashboard

After starting the application, access the Eureka dashboard:

```text
http://localhost:8761
```

The dashboard displays all registered microservice instances and their current status.

## Integration with Microservices

To register a microservice with Eureka:

```properties
spring.application.name=product-service

eureka.client.service-url.defaultZone=http://localhost:8761/eureka
```

Add the Eureka Client dependency:

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
```

Registered services become discoverable by other microservices using their service name instead of hardcoded URLs.

## Future Enhancements

* Distributed tracing
* Centralized configuration management
* Containerization using Docker
* Kubernetes deployment support
* Multi-node Eureka cluster setup

## Author

Ekanath S M R

Backend Microservices | Spring Boot | Java | Distributed Systems
