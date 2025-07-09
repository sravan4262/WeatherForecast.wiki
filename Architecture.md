# ☁️ Architecture Overview

This section outlines the core components of the WeatherForecast cloud-native project and how they interact within Azure.

---

## 🏗️ System Architecture Diagram

```mermaid
graph TB
    %% Client Layer
    Clients["🖥️ Internal & B2B Clients"]
    
    %% Client Authentication
    AADClient["🔐 Azure AD"]
    
    %% API Gateway
    APIM["🌐 Azure API Management"]
    
    %% Core Services
    AKS["☸️ AKS (.NET Web API)<br/>- Weather/Location APIs<br/>- Natural Language Query API"]
    
    %% Authentication
    AAD["🔐 Azure AD"]
    AuthServer["🔑 Authorization Server"]
    
    %% Data Layer
    SQL["🗃️ Azure SQL Database"]
    OpenMeteo["🌤️ OpenMeteo API"]
    
    %% Event Processing
    ServiceBus["📬 Azure Service Bus"]
    Topic["📋 Location-Events Topic"]
    SubInserted["📥 location-inserted"]
    SubUpdated["📥 location-updated"]
    Worker["⚙️ Worker Process"]
    Function["⚡ Azure Function"]
    Cosmos["🌌 Azure Cosmos DB"]
    
    %% Authentication Flow
    Clients -->|Login| AADClient
    AADClient -.->|Token| Clients
    
    %% Main API Flow
    Clients -->|API Call + Token| APIM
    APIM -->|Validate Token| AuthServer
    AuthServer -->|Verify| AAD
    APIM -->|Forward Request| AKS
    AKS --> SQL
    AKS --> OpenMeteo
    
    %% Internal Authentication
    AKS -->|Service Identity| AAD
    
    %% Event Flow
    AKS --> ServiceBus
    ServiceBus --> Topic
    Topic --> SubInserted
    Topic --> SubUpdated
    SubInserted --> Worker
    SubUpdated --> Function
    Function --> Cosmos
    
    %% Styling
    classDef client fill:#64b5f6,color:#fff
    classDef gateway fill:#1976d2,color:#fff
    classDef core fill:#0078d4,color:#fff
    classDef auth fill:#ff9800,color:#fff
    classDef data fill:#757575,color:#fff
    classDef event fill:#4caf50,color:#fff
    classDef subscription fill:#2e7d32,color:#fff
    classDef external fill:#9c27b0,color:#fff
    
    class Clients client
    class APIM gateway
    class AKS core
    class AAD,AADClient,AuthServer auth
    class SQL,Cosmos data
    class ServiceBus,Topic,Worker,Function event
    class SubInserted,SubUpdated subscription
    class OpenMeteo external
```

## 🔄 CI/CD Pipeline Flow

```mermaid
graph LR
    %% Source Control
    Dev["Developer"]
    Repo["GitHub Repository"]
    
    %% CI/CD Pipeline
    Actions["GitHub Actions"]
    Build["Build & Test"]
    Docker["Docker Build"]
    
    %% Azure Services
    ACR["Azure Container Registry"]
    KeyVault["Azure Key Vault"]
    
    %% Database
    DACPAC["DACPAC Build"]
    SQLDeploy["SQL Database Deploy"]
    
    %% Deployment Targets
    AKS["AKS Deployment"]
    Functions["Azure Functions Deploy"]
    
    %% Flow Steps
    Dev -->|Push Code| Repo
    Repo -->|Trigger| Actions
    Actions -->|Start CI| Build
    Build -->|Build Images| Docker
    Docker -->|Push Images| ACR
    
    %% Database Flow
    Actions -->|Build DB| DACPAC
    DACPAC -->|Deploy Schema| SQLDeploy
    
    %% Secret Management
    KeyVault -.->|Secrets| Actions
    KeyVault -.->|Connection Strings| AKS
    KeyVault -.->|Config| Functions
    
    %% Deployment Flow
    ACR -->|Pull Images| AKS
    ACR -->|Deploy Functions| Functions
    
    %% Styling
    classDef source fill:#2196f3,color:#fff
    classDef cicd fill:#4caf50,color:#fff
    classDef azure fill:#ff9800,color:#fff
    classDef deploy fill:#9c27b0,color:#fff
    classDef secrets fill:#f44336,color:#fff
    
    class Dev,Repo source
    class Actions,Build,Docker,DACPAC cicd
    class ACR,SQLDeploy azure
    class AKS,Functions deploy
    class KeyVault secrets
```

## 🤖 Natural Language Query API Flow

```mermaid
graph LR
    %% Input Layer
    NLInput["📝 Natural Language Input<br/>e.g., 'Show me last accessed locations.'"]
    
    %% API Processing
    NLEndpoint["🔍 Natural Language Query API<br/>(POST /api/weatherForecastOpenAi/getLocationsByNaturalLanguage)"]
    
    %% Text Processing
    Parser["⚙️ NL Parser<br/>(Extract Intent & Parameters)"]
    QueryBuilder["🔧 Query Builder<br/>(Convert to SQL/LINQ)"]
    
    %% Database Query
    LocationsTable["🗃️ Locations Table<br/>(Azure SQL Database)"]
    
    %% Response
    Results["📊 Structured Results<br/>(JSON Response)"]
    
    %% Flow
    NLInput --> NLEndpoint
    NLEndpoint --> Parser
    Parser --> QueryBuilder
    QueryBuilder --> LocationsTable
    LocationsTable --> Results
    
    %% Styling
    classDef input fill:#e3f2fd,color:#000
    classDef api fill:#1976d2,color:#fff
    classDef processing fill:#4caf50,color:#fff
    classDef database fill:#757575,color:#fff
    classDef output fill:#9c27b0,color:#fff
    classDef examples fill:#fff3e0,color:#000
    
    class NLInput input
    class NLEndpoint api
    class Parser,QueryBuilder processing
    class LocationsTable database
    class Results output
    class Examples examples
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
- **Key Features:**
  - Traditional REST endpoints for weather forecasts and location data
  - **🤖 Natural Language Query API:** Processes natural language input to query location data
  - Event publishing to Service Bus for location changes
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
- **Protocol:** OAuth 2.0 / OpenID Connect (OIDC) that supports both Internal and B2B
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