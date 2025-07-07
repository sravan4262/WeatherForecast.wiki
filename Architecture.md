# Architecture
☁️ Architecture Overview
This section outlines the core components of the WeatherForecast cloud-native project and how they interact in an Azure environment.

🌐 API Gateway
Service: Azure API Management (APIM)
Purpose: Acts as a unified and secure entry point for external clients accessing the Web API.
URL: https://weatherforecastapims.azure-api.net

🧩 Web API
Technology: .NET 8 Web API
Hosted On: Azure Kubernetes Service (AKS)
Purpose: Handles business logic and exposes weather data and location services via RESTful endpoints.
Swagger URL: http://weatherforecast.canadacentral.cloudapp.azure.com/swagger


⚡ Azure Functions
Trigger Types:
HTTP (POST)
Event-Driven (Azure Service Bus Topic Subscription)
Purpose:
HTTP Function: Accepts incoming POST requests and writes the payload into Azure Cosmos DB (e.g., location data, telemetry).
Event Function: Subscribes to Azure Service Bus Topic, listens for published domain events (e.g.LocationUpdated), and writes them into Cosmos DB or other sinks.
Use Cases:
Enable decoupled, asynchronous processing of application events.
Extend API functionality without tightly coupling event processing to the Web API.

🗃️ Databases
Azure SQL Database
Used for relational data storage (e.g., Locations, WeatherForecasts).
Azure Cosmos DB
Used for NoSQL/event data storage such as event logs and audit trails.

🐳 Container Registry
Service: Azure Container Registry (ACR)
Purpose: Stores Docker images for:
Web API
Azure Functions

🔐 Authentication & Authorization
Provider: Azure Active Directory (Azure AD)
Protocol: OAuth 2.0 / OpenID Connect (OIDC)
Purpose: Secures API endpoints using token-based access and authorization policies.

🧭 Secret Management
Service: Azure Key Vault
Purpose: Secure storage and access to secrets such as:
Database connection strings
Service Bus keys
ACR credentials (if needed)

🔁 CI/CD Pipeline
Tool: GitHub Actions
Key Capabilities:
Builds and pushes Docker images to ACR
Deploys Web API to AKS
Publishes SQL changes using DACPAC
Deploys Azure Functions
Replaces secrets dynamically from Key Vault during build

[Back: Home](Home) | [Next: Components](Components)