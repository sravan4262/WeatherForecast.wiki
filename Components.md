# 🧩 Components

This document provides an overview of all the components and services that make up the WeatherForecast project.

---

## 🌐 .NET Web API

**Location:** `WeatherForecast` directory

**Purpose:** Core weather and location API endpoints

**Technology:** .NET 8, ASP.NET Core Web API

**Deployment:**
- Containerized using Docker
- Deployed to Azure Kubernetes Service (AKS)

**Exposure:**
- Externally accessible via Azure API Management (APIM)
- Example URL: `https://weatherforecastapims.azure-api.net/locations`

**Authentication:**
- Secured via OAuth 2.0 / OpenID Connect (OIDC)
- Integrated with Azure Active Directory (Azure AD)
- Protected by authorization policies requiring scopes (e.g., `location.locations`)

**Database Integration:**
- Connects to Azure SQL Database
- Connection string retrieved securely from Azure Key Vault during CI/CD

**External API Integration:**
- Calls OpenMeteo API to retrieve real-time weather forecast data
- Provides actual weather information instead of mock data
- Enhances the default WeatherForecast controller with live weather data

**🤖 AI Search Integration:**
- **Natural Language Query API:** Processes natural language input to query location data
- **Endpoint:** `POST /api/weatherForecastOpenAi/getLocationsByNaturalLanguage`
- **Functionality:**
  - Accepts human-readable queries (e.g., "Give me last accessed locations.")
  - Extracts intent and parameters from natural language input
  - Converts parsed input to SQL/LINQ queries against the Locations table
  - Returns structured JSON results with matching location data

**Dockerfile:** Located at `WeatherForecast/Dockerfile`

---

## ⚡ Azure Function - HTTP Trigger

**Location:** `WeatherForecast.Function` directory

**Purpose:**
- Processes incoming HTTP POST requests
- Writes request payloads into Azure Cosmos DB

**Technology:** .NET, Azure Functions runtime

**Deployment:**
- Containerized with Docker
- Deployed to Azure Function App

**Database Integration:** Azure Cosmos DB

**Dockerfile:** `WeatherForecast.Function/Dockerfile`

---

## ⚡ Azure Function - Service Bus Trigger

**Location:** `LocationEventConsumer.Function` (example name)

**Purpose:**
- Consumes Azure Service Bus Topic messages
- Processes `LocationUpdated` events

**Technology:** .NET Azure Function, triggered by Service Bus

**Deployment:**
- Packaged and deployed to Azure Function App
- Scales automatically based on event traffic

**Use Case:** Enables event-driven architecture with async processing

---

## 🧵 Worker Service (Background Processor)

**Location:** `LocationEventConsumer` directory

**Purpose:**
- Background .NET Worker to consume **Azure Service Bus** messages
- Handles `LocationInserted` domain events in a long-running service

**Technology:** .NET Worker SDK + Azure.Messaging.ServiceBus

**Deployment:**
- Can be containerized and hosted separately (optional)
- Ideal for internal services that continuously run

**Use Case:** Alternative to Function App for Service Bus message consumption; better for persistent logic/state management

---

## 🗃️ SQL Database Project

**Location:** `WeatherForecast_DB` directory

**Purpose:**
- Defines schema for **Azure SQL Database**
- Contains DACPAC deployment artifacts

**Deployment:** Published via CI/CD pipeline using `sqlpackage`

**Secrets:** Connection strings injected from **Azure Key Vault**

---

## 🖥️ Console App - OAuth Tester

**Location:** `AuthenticationTester`

**Purpose:**
- Simulates OAuth 2.0 login flow
- Helps test token acquisition and debug authentication issues

---

## ✅ Unit Tests

**Locations:**
- `WeatherForecast.WebApi.UnitTests`
- `WeatherForecast.Domain.UnitTests`

**Purpose:**
- Test Web API logic and domain services
- Ensure regression safety and correctness

---

[⬅️ Back: Architecture](Architecture) | [🏠 Home](Home) | [Next: Azure Resources ➡️](Azure-Resources)