# Data Flow Diagram – Authorized Security Lab

## Architecture

```mermaid
flowchart TD
    A[Security Tester - Kali Linux]
    B[Firefox Browser]
    C[Local Host - 127.0.0.1:3000]
    D[Docker Port Mapping]
    E[OWASP Juice Shop Container]
    F[Application Internal Data]

    A -->|Authorized Testing| B
    B -->|HTTP Request| C
    C -->|Port 3000| D
    D -->|Forward Request| E
    E -->|Application Data Access| F
    F -->|Response| E
    E -->|HTTP Response| B

    subgraph LAB["Authorized Local Lab Boundary"]
        B
        C
        D
        E
        F
    end
```

## Components

- Kali Linux: Security testing machine.
- Firefox: Browser used to access the lab.
- Local Host: Lab application available at 127.0.0.1:3000.
- Docker: Runs the Juice Shop container.
- Juice Shop: Intentionally vulnerable practice web application.
- Application Internal Data: Abstract representation of application data.

## Trust Boundary

The application is bound to localhost and runs in Docker. Testing is restricted to the local lab.

## Security Note

This diagram represents the documented lab architecture. Internal application data flow is shown abstractly and should not be treated as a verified database architecture.
