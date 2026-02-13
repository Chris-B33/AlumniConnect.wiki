# Architecture Overview
## Architectural Strategy

AlumniConnect adopts a hybrid architectural model, combining:
- Microservices Architecture
- Layered Backend Architecture
- Component-Based Frontend Architecture

This design reflects structured trade-off analysis performed as part of the CS4135 Software Architectures module.

## Why Microservices?
### Advantages:
- Independent service scaling
- Clear domain isolation
- Explicit service boundaries
- Independent deployment potential

### Trade-offs:
- Increased infrastructure complexity
- Inter-service communication overhead
- Gateway configuration requirements

The microservices model was selected to prioritise scalability and long-term extensibility over structural simplicity.

## Architectural Principles
- Separation of concerns
- Low coupling
- High cohesion
- Clear domain boundaries
- Stateless services
- API contract abstraction via DTOs
- DTOs decouple internal entity models from external API contracts, enabling safe evolution of internal service implementations.