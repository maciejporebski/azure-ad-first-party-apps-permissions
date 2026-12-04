# Azure Cognitive Search
## Service Principal Names
- https://search.azure.com
- 880da380-985e-4198-81b9-e05b1cc53158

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
| user_impersonation | a4165a31-5d9e-4120-bd1e-9d88c66fd3b8 | user_impersonation  | Access Azure Cognitive Search | User |

