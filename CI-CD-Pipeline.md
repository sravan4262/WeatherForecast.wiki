# 🚀 CI/CD Pipeline (GitHub Actions)

The project leverages a robust **GitHub Actions** pipeline, defined in:

📂 `.github/workflows/main.yaml`

This pipeline automates all deployment and testing steps on every commit to the `main` branch.

---

## 🔄 CI/CD Workflow Overview

### 🛠️ **Build .NET Projects**
- Compiles:
  - Web API (`WeatherForecast`)
  - Azure Function (`WeatherForecast.Function`)
  - Unit test projects

### 🧪 **Run Unit Tests**
- Executes all unit tests to ensure code quality and prevent regressions

### 🐳 **Build Docker Images**
- Builds images for:
  - Web API
  - Azure Function

### 📤 **Push Images to ACR**
- Pushes the Docker images to **Azure Container Registry (ACR)** for centralized and secure storage

### 🗃️ **SQL Database Deployment**
- Publishes the SQL project to **Azure SQL Database**
- Fetches the connection string securely from **Azure Key Vault**

### ⚡ **Azure Function Deployment**
- Deploys the containerized function image to **Azure Function App**

### ☸️ **AKS Deployment**
- Deploys the Web API Docker image to **Azure Kubernetes Service (AKS)**
- Uses `kubectl` with Azure AD authentication for secure cluster access

---

## 🔐 Secure Access & Secrets Management

### 🔑 **Azure Key Vault Integration**
- Secrets like SQL connection strings are retrieved at runtime and injected securely
- Prevents hardcoded credentials and promotes secure configuration

### 👤 **Service Principal Authentication**
- A dedicated Azure Service Principal is used by the pipeline with the following roles:
  - `AcrPush`
  - `Azure Kubernetes Service Cluster Admin Role`
- **Enables:**
  - Secure login to Azure
  - Cluster access via `kubectl`
  - ACR image operations

### 📵 **Local Accounts Not Required**
- The pipeline uses Azure AD integration to authenticate with AKS, even when local accounts are disabled

---

[⬅️ Back: Authentication & Authorization](Authentication-Authorization) | [🏠 Home](Home) | [Next: Getting Started ➡️](Getting-Started)