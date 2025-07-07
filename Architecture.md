# ☁️ Architecture Overview

This section outlines the core components of the WeatherForecast cloud-native project and how they interact within Azure.

---

## 🏗️ System Architecture Diagram

```
┌─────────┐      ┌─────────────────────┐      ┌─────────────────────┐      ┌─────────────────────┐
│ Client  │ ───► │ Azure API Management│ ───► │ AKS (.NET Web API)  │ ───► │ Azure SQL Database  │
└─────────┘      └─────────────────────┘      └─────────────────────┘      └─────────────────────┘
     │                       │                            │                             │
     │                       │                            │                             │
     │                       ▼                            ▼                             │
     │                 ┌─────────────────┐          ┌─────────────────┐                 │
     └──────────────►  │ Azure AD (OIDC/ │          │ (OIDC / OAuth)  │ ◄───────────────┘
                       │   OAuth 2.0)    │          └─────────────────┘
                       └─────────────────┘
                                                            │
                                                            │ Publishes Events
                                                            ▼
                                                  ┌──────────────────────┐
                                                  │ Azure Service Bus    │
                                                  └──────────────────────┘
                                                            │
                                                            ▼
                                             ┌──────────────────────────────┐
                                             │   Location-Events Topic      │
                                             └──────────────────────────────┘
                                                    │                │
                                                    │                │
                                                    ▼                ▼
                                    ┌────────────────────────┐   ┌────────────────────────┐
                                    │ location-inserted      │   │ location-updated       │
                                    │   (Subscription)       │   │   (Subscription)       │
                                    └─────────────┬──────────┘   └─────────────┬──────────┘
                                                  │                          │
                                                  ▼                          ▼
                                         ┌───────────────┐           ┌───────────────┐
                                         │ Worker Process│           │ Azure Function│
                                         └───────────────┘           └───────────────┘
                                                                              │
                                                                              ▼
                                                                   ┌─────────────────┐
                                                                   │ Azure Cosmos DB │
                                                                   └─────────────────┘
```

## 🔄 CI/CD Pipeline Flow

```
┌─────────────────────┐         ┌─────────────────────┐         ┌─────────────────────┐
│ GitHub Actions      │ ──────► │ Azure Container     │ ◄────── │ AKS / Functions     │
│ (CI/CD Pipeline)    │  Push   │ Registry (ACR)      │  Pull   │ (Pull Docker        │
│                     │  Images │                     │  Images │  Images)            │
└─────────────────────┘         └─────────────────────┘         └─────────────────────┘

┌─────────────────────┐
│ Azure Key Vault     │ ◄─── Secrets for DB, Service Bus, ACR, etc.
└─────────────────────┘
```


## 🌐 API Gateway

- **Service:** Azure API Management (APIM)  
- **Purpose:** Unified, secure entry point for external clients accessing the Web API  
- **URL:** [weatherforecastapims.azure-api.net](https://weatherforecastapims.azure-api.net)

---

## 🧩 Web API

- **Technology:** .NET 8 Web API  
- **Hosted On:** Azure Kubernetes Service (AKS)  
- **Purpose:** Handles business logic and exposes weather/location services via RESTful endpoints  
- **Swagger:** [API Docs](http://weatherforecast.canadacentral.cloudapp.azure.com/swagger)

---

## ⚡ Azure Functions

- **Trigger Types:**  
  - HTTP (POST)  
  - Event-Driven (Azure Service Bus Topic Subscription)
- **Purpose:**  
  - **HTTP Function:** Accepts POST requests, writes payloads to Azure Cosmos DB (e.g., location data, telemetry)  
  - **Event Function:** Subscribes to Service Bus Topic, listens for domain events (e.g., `LocationUpdated`), writes to Cosmos DB or other sinks
- **Use Cases:**  
  - Decoupled, asynchronous event processing  
  - Extend API functionality without tightly coupling to the Web API

---

## 🗃️ Databases

- **Azure SQL Database:**  
  Relational data storage (e.g., Locations, WeatherForecasts)
- **Azure Cosmos DB:**  
  NoSQL/event data storage (e.g., event logs, audit trails)

---

## 🐳 Container Registry

- **Service:** Azure Container Registry (ACR)  
- **Purpose:** Stores Docker images for:  
  - Web API  
  - Azure Functions

---

## 🔐 Authentication & Authorization

- **Provider:** Azure Active Directory (Azure AD)  
- **Protocol:** OAuth 2.0 / OpenID Connect (OIDC)  
- **Purpose:** Secures API endpoints using token-based access and authorization policies

---

## 🧭 Secret Management

- **Service:** Azure Key Vault  
- **Purpose:** Secure storage and access for:  
  - Database connection strings  
  - Service Bus keys  
  - ACR credentials (if needed)

---

## 🔁 CI/CD Pipeline

- **Tool:** GitHub Actions  
- **Key Capabilities:**  
  - Build & push Docker images to ACR  
  - Deploy Web API to AKS  
  - Publish SQL changes using DACPAC  
  - Deploy Azure Functions  
  - Replace secrets dynamically from Key Vault during build

---

[⬅️ Back: Home](Home) | [Next: Components ➡️](Components)