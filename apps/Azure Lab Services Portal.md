# Azure Lab Services Portal
## Service Principal Names
- 835b2a73-6e10-4aa5-a979-21dfda45231c
- https://labs.azure.com
- https://insiders.labs.azure.com
- https://dev.labs.azure.com
- https://local.dev.labs.azure.com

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
| access_as_user | 6c94cf9e-91bf-401e-ac28-4d226d44f58c | access_as_user | Allows users to access Azure Lab Services resources. | User |

