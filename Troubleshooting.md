# 🛠️ Troubleshooting

Find solutions to common issues encountered during development, deployment, and operation of the WeatherForecast project.

---

## ❌ 500 Internal Server Error (Web API on AKS)

**🔍 Symptoms**
- API fails to respond
- Pods enter `CrashLoopBackOff` state

**🧪 Diagnosis**
- View logs:
  ```sh
  kubectl logs <pod-name> -n <namespace>
  ```
- Or use Azure Portal → AKS Cluster → Monitoring → Logs → ContainerLogV2

**⚠️ Common Causes**
- Missing environment variables (e.g., database connection strings)
- Unhandled exceptions in `Program.cs` or `Startup.cs`
- Misconfigured file paths
- Missing .NET runtime inside container

**🛠️ Fix**
- Ensure the correct base image is used in your Dockerfile:
  ```Dockerfile
  FROM mcr.microsoft.com/dotnet/aspnet:8.0
  ```
- If you're using a different architecture (e.g., M1/M2 Mac), consider:
  ```Dockerfile
  FROM mcr.microsoft.com/dotnet/aspnet:8.0-alpine-arm64v8
  ```

---

## ❌ localhost:8080 Connection Refused (in CI/CD)

**🧪 Error**
```
couldn't get current server API group list: Get "http://localhost:8080/api?timeout=32s": dial tcp [::1]:8080: connect: connection refused
```

**🧠 Cause**
- `kubectl` is defaulting to a local address instead of your AKS cluster or port configuration in .NET Web API.

**🛠️ Fix**
- Use manual kubeconfig construction in your GitHub Actions workflow:
  ```yaml
  - run: |
      az aks get-credentials --resource-group ${{ env.RESOURCE_GROUP }} --name ${{ env.CLUSTER_NAME }} --overwrite-existing
  ```

---

## ❌ 404 Not Found (Accessing API via Azure API Management)

**🧠 Cause**
- Incorrect backend URL path forwarded from APIM.

**🛠️ Fix Options**
- **Option 1: Adjust Backend Service URL**
  - Set Service URL in APIM to:
    ```
    http://weatherforecast.canadacentral.cloudapp.azure.com
    ```
- **Option 2: Use Rewrite URL Policy**
  - Set clean path (e.g., `/locations`)
  - Add policy in "Inbound Processing":
    ```xml
    <rewrite-uri template="/api/location/locations" />
    ```

---

## ❌ 401 Unauthorized (Access via APIM)

**🧠 Cause**
- Missing or invalid subscription key.

**🛠️ Fix**
- Go to APIM → Products → [Your Product] → Subscriptions
- Get or create a valid key
- Send it in the request:
  - Header: `Ocp-Apim-Subscription-Key: YOUR_KEY`
  - Or as a query param: `?subscription-key=YOUR_KEY`

---

## ❌ AuthorizationPolicy named 'location.locations' was not found

**🧠 Cause**
- Missing policy configuration in .NET Web API or Azure AD scope setup.

**🛠️ Fix**
- Define Policy in `Program.cs`:
  ```csharp
  options.AddPolicy("location.locations", policy =>
  {
      policy.RequireAuthenticatedUser();
      policy.RequireClaim("http://schemas.microsoft.com/identity/claims/scope", "location.locations");
  });
  ```
- **Expose Scope in Azure AD:**
  - App Registration → Expose an API → Add scope `location.locations`
- **Grant Permissions to Client App:**
  - App Registration → API permissions → Add permission for `location.locations` scope
  - Grant Admin Consent

---

## ❌ Database Connectivity Failure (SQL or Cosmos DB)

**🧠 Cause**
- Database public network access is disabled or not allowing your AKS/Function outbound IPs.

**🔎 Symptoms**
- Timeout or "connection refused" errors from Azure SQL or Cosmos DB

**🛠️ Solution A: Allow Public IPs (Quick & Temporary)**
- Identify Outbound IPs:
  - **AKS:** Check AKS Properties → Networking
  - **Function App:** Go to Function → Properties → Outbound IPs
- Add to Firewall:
  - **SQL DB:** Networking → Firewall rules → Add IPs
  - **Cosmos DB:** Networking → Selected Networks → Add IPs

**✅ Solution B (Recommended): Use Private Endpoints**
- Deploy AKS and Function into Virtual Network (VNet)
- Enable VNet Integration for Function App
- Add Private Endpoints for:
  - Azure SQL Database
  - Azure Cosmos DB
- 📌 This approach is more secure and avoids reliance on public IPs.

---

[⬅️ Back: Getting Started](Getting-Started) | [🏠 Home](Home) | [Next: Future Enhancements ➡️](Future-Enhancements)