# 🧰 Getting Started

Follow this guide to set up and run the **WeatherForecast** project locally and understand its automated deployment workflow.

---

## ✅ Prerequisites
Ensure the following tools and services are installed or configured:

- ✅ **Visual Studio Code** with C# and Azure extensions
- ✅ **.NET 8 SDK**
- ✅ **Azure Subscription** (Free for first 12 months)
- ✅ **Azure CLI** (`az`)
- ✅ **Docker Desktop**
- ✅ **kubectl** (Kubernetes CLI)
- ✅ **GitHub Account**

---

## 💻 Local Development

### 🔽 Clone the Repository
```sh
git clone https://github.com/sravan4262/WeatherForecast.git
cd WeatherForecast
```

### 📦 Restore .NET Dependencies
```sh
dotnet restore
```

### ▶️ Run the Web API Locally
```sh
cd WeatherForecast/WeatherForecast
dotnet run
```
The API will typically be available at:
```
https://localhost:<port>
```

---

## 🔐 Test OAuth Workflow (Console App)
- Open the **AuthenticationTester** project.
- Configure it with your Azure AD App Registration (client ID, tenant ID, etc.).
- Run the console app to:
  - Request an access token from Azure AD
  - Test authentication against the secured Web API
- 💡 *Run the Web API in parallel while testing the OAuth flow.*

---

## 🚀 Deployment (CI/CD Pipeline)
Deployment is automated using **GitHub Actions**.

### ⚙️ Configure Azure Resources
Ensure the following Azure resources are provisioned and configured:
- Azure Kubernetes Service (AKS)
- Azure API Management (APIM)
- Azure Container Registry (ACR)
- Azure Function App
- Azure SQL Database
- Azure Cosmos DB
- Azure Key Vault
- Azure AD App Registrations

### 🔐 Set GitHub Secrets
In your GitHub repository settings, configure the following secrets:
- `AZURE_CREDENTIALS`: JSON for Azure Service Principal (used by GitHub Actions)

### 📦 Trigger Deployment
Any push to the `main` branch will:
- 🔧 Build the app
- 🧪 Run tests
- 🐳 Build and push Docker images
- ☸️ Deploy to AKS and Function App
- 🗃️ Deploy SQL database

✅ CI/CD is fully automated and integrated with **Azure Key Vault** for secret management.

---

[⬅️ Back: CI/CD Pipeline](CI-CD-Pipeline) | [🏠 Home](Home) | [Next: Troubleshooting ➡️](Troubleshooting)