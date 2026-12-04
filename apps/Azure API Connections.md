# Azure API Connections
## Service Principal Names
- https://apihub.azure.com
- https://tokenvault.azure.net
- https://power-apis-usgov001-sovereign.consent.azure-apihub.us
- https://power-apis-usgov001-sovereign.azure-apihub.us
- https://tokenstore.azure.net
- https://power-apis-usdod-001.azure-apihub.us
- https://apiconnection.azure.net
- fe053c5f-3692-4f14-aef2-ee34fc081cae

 ## Permissions
- [Application Permissions](#application-permissions)
- [Delegated Permissions](#delegated-permissions)

## Application Permissions
Your application runs as a background service or daemon without a signed-in user.

| Role | Role Id | Display Name | Description |
|---|---|---|---|

## Delegated Permissions
Your application needs to access the API as the signed-in user. 

| Role | Role Id | Display Name | Description | Consent Type |
|---|---|---|---|---|
| Runtime.All | 6c3012bf-22c1-4bb5-959b-dff738314144 | Access Azure API Connections runtime service API | Have full access to the Azure API Connection service. | User |

