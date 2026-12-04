# KustoService
## Service Principal Names
- https://kusto.aria.microsoft.com/
- 2746ea77-4702-4b45-80ca-3c97e680e8b7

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
| user_impersonation | 00d678f0-da44-4b12-a6d6-c98bcfd1c5fe | Access Azure Data Explorer | Allow the application to access Azure Data Explorer on behalf of the signed-in user. | User |

