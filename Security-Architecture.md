# Security Architecture

Security is a primary architectural driver in AlumniConnect.

---

## Authentication

- Stateless authentication using JSON Web Tokens (JWT)  
- Custom authentication filters  
- Token-based request validation  

Stateless authentication aligns with microservices scalability principles.

---

## Authorisation

- Role-Based Access Control (RBAC)  
- Method-level protection via @PreAuthorize  
- Role-specific route restrictions  

---

## Additional Security Measures

- CORS configuration for frontend-backend integration  
- Global exception handling  
- Standardised error responses  

Security decisions support scalability, reliability, and clean separation of security responsibilities.