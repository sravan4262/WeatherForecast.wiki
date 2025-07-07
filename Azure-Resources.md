# ☁️ Azure Services Overview

This project is built with a **cloud-native architecture** and integrates with a range of Azure services to ensure scalability, security, and maintainability.

---

## 🔧 Core Azure Services Used

### 🐳 **Azure Kubernetes Service (AKS)**
- Hosts and runs the containerized **.NET Web API**
- Ensures high availability and scalability

### 🌐 **Azure API Management (APIM)**
- Acts as the API Gateway for the Web API
- Provides external exposure
- Manages security policies
- Enables rate limiting, subscriptions, and developer portal

### ⚡ **Azure Functions App**
- Hosts containerized Azure Functions
- Includes HTTP-triggered and Service Bus-triggered functions
- Performs event-driven data processing into **Cosmos DB**

### 🗃️ **Azure SQL Database**
- Relational database used by the Web API
- Stores and queries structured data

### 🌌 **Azure Cosmos DB**
- NoSQL database used primarily by Azure Functions
- Stores events and logs

### 📦 **Azure Container Registry (ACR)**
- Stores Docker images built by the GitHub Actions CI/CD pipelines for:
  - Web API
  - Azure Functions
  - Worker Services

### 🔐 **Azure Key Vault**
- Secure storage for:
  - Database connection strings
  - Service Bus credentials
  - Other sensitive secrets and config

### 👤 **Azure Active Directory (Azure AD)**
- Provides identity and access control via:
  - OAuth 2.0 / OpenID Connect (OIDC)
- Secures APIs with role-based access and scoped claims

---

[⬅️ Back: Components](Components) | [🏠 Home](Home) | [Next: Authentication & Authorization ➡️](Authentication-Authorization)