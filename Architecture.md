# ☁️ Architecture Overview

This section outlines the core components of the WeatherForecast cloud-native project and how they interact within Azure.

---

## 🏗️ System Architecture Diagram

```mermaid
graph TB
    %% Client and External B2B
    Client["🖥️ Client<br/>(Internal/B2B)"]
    B2B["🏢 External B2B<br/>Organizations"]
    
    %% Core Services
    APIM["🌐 Azure API<br/>Management"]
    AKS["☸️ AKS<br/>(.NET Web API)"]
    SQL["🗃️ Azure SQL<br/>Database"]
    
    %% Authentication
    AAD["🔐 Azure AD<br/>(OIDC/OAuth 2.0)"]
    AuthServer["🔑 Authorization<br/>Server"]
    
    %% Event-Driven Architecture
    ServiceBus["📬 Azure<br/>Service Bus"]
    Topic["📋 Location-Events<br/>Topic"]
    SubInserted["📥 location-inserted<br/>(Subscription)"]
    SubUpdated["📥 location-updated<br/>(Subscription)"]
    Worker["⚙️ Worker<br/>Process"]
    Function["⚡ Azure<br/>Function"]
    Cosmos["🌌 Azure<br/>Cosmos DB"]
    
    %% External API
    OpenMeteo["🌤️ OpenMeteo<br/>API"]
    
    %% Main Flow
    Client -->|"API Call"| APIM
    APIM -->|"Forward Request"| AKS
    AKS -->|"DB Query"| SQL
    AKS -->|"Fetch Weather"| OpenMeteo
    
    %% Authentication Flow - Internal
    Client -->|"Get Token (Internal)"| AAD
    AKS -->|"Validate Token"| AAD
    
    %% Authentication Flow - B2B
    B2B -->|"B2B Authentication"| AAD
    B2B -->|"API Call (with token)"| APIM
    
    %% Login Redirect Flow
    APIM -->|"Login Redirect (if needed)"| AuthServer
    AuthServer -->|"User Login"| AAD
    AAD -->|"Return Token"| AuthServer
    AuthServer -->|"Redirect with Token"| Client
    
    %% Event-Driven Flow
    AKS -->|"Publishes Events"| ServiceBus
    ServiceBus -->|"Topic Message"| Topic
    Topic -->|"Route Message"| SubInserted
    Topic -->|"Route Message"| SubUpdated
    SubInserted -->|"Subscription Delivery"| Worker
    SubUpdated -->|"Subscription Delivery"| Function
    Function -->|"Write"| Cosmos
    
    %% Styling
    classDef client fill:#64b5f6,color:#fff
    classDef b2b fill:#81c784,color:#fff
    classDef azure fill:#0078d4,color:#fff
    classDef auth fill:#ff9800,color:#fff
    classDef event fill:#4caf50,color:#fff
    classDef external fill:#9c27b0,color:#fff
    
    class Client client
    class B2B b2b
    class APIM,AKS,SQL,ServiceBus,Topic,Worker,Function,Cosmos azure
    class AAD,AuthServer auth
    class SubInserted,SubUpdated event
    class OpenMeteo external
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