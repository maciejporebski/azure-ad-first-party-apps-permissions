# Azure Data Lake
## Service Principal Names
- https://KonaCompute.net
- https://datalake.azure.net/
- e9f49c6b-5ce5-44c8-925d-015017e9f7ad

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
| user_impersonation | 9f15d22d-3cdf-430f-ba48-f75401c0408e | Have full access to the Azure Data Lake service | Allow the application full access to the Azure Data Lake service on behalf of the signed-in user | User |

