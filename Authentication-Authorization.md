# 🔐 Authentication & Authorization

The Web API is secured using **OAuth 2.0 / OpenID Connect (OIDC)** through **Azure Active Directory (Azure AD)** to ensure secure access and granular permission control.

---

## 🔧 Azure AD App Registrations

### 🔒 **Web API Registration (Resource / Audience)**
- **Internal Tenant Registration:** Registers the Web API as a protected resource in the primary Azure AD tenant
- **B2B External Registration:** Separate registration for external B2B organizations in their own tenants
- Defines and exposes custom scopes (e.g., `location.locations`)
- Acts as the audience for access tokens from both internal and B2B clients

### 📱 **Client Application Registrations (Console App / Postman / Other Apps)**
- **Internal Client Registration:** Registered in the same tenant as the Web API for internal users
- **B2B Client Registration:** Registered in external B2B organization tenants with appropriate permissions
- Both registration types request delegated permissions to the Web API's exposed scopes
- Cross-tenant access enabled through Azure AD B2B collaboration

---

## 🛡️ Authorization in Web API

**Authorization Policy:** `location.locations`

Defined in `Program.cs` of the Web API:

```csharp
options.AddPolicy("RequiresForecastRetrieveAllScope", policy =>
{
    policy.RequireAuthenticatedUser();
    policy.RequireClaim("http://schemas.microsoft.com/identity/claims/scope", "location.locations");
});
```

- Ensures that only authenticated users with the correct scope can access protected endpoints
- Secures APIs on a per-endpoint basis using the `[Authorize]` attribute

---

## 🧑‍💼 Identity for Automation & Access

### 📌 **Azure AD Managed Identity & Service Principals**

#### 🔧 **Service Principals (CI/CD Automation)**
- Example: `github-acr-sp`
- Used in GitHub Actions to:
  - Push Docker images to Azure Container Registry (ACR)
  - Deploy to Azure Kubernetes Service (AKS)
- **Roles Assigned:**
  - `AcrPush`
  - `Azure Kubernetes Service Cluster Admin Role`

#### 🔐 **Managed Identity for AKS Pods**
- AKS workloads access Azure resources without credentials
- **Common usage:**
  - Accessing Azure Key Vault to fetch secrets at runtime
- **Configured using:**
  - Azure Workload Identity (**Recommended**)
  - OR Managed Identity Binding (legacy)

---

[⬅️ Back: Azure Resources](Azure-Resources) | [🏠 Home](Home) | [Next: CI/CD Pipeline ➡️](CI-CD-Pipeline)