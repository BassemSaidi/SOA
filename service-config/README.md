# Service Config

This folder contains external configuration for the microservices.

Each Spring Boot service imports settings from its matching folder using `spring.config.additional-location` in `src/main/resources/application.properties`.

- `order`
- `inventory-service`
- `shipping-service`
- `gateway-service`
- `discovery-service`
- `payment-service` (Node.js `.env` file)
