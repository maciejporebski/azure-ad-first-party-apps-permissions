# Dynamics Data Integration
## Service Principal Names
- https://IntegratorApp.com
- 2e49aa60-1bd3-43b6-8ab6-03ada3d9f08b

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
| user_impersonation | 5c9d6e0e-0f69-4535-848c-a8f9585a3dc6 | Access Dynamics Data Integration | Allow the application to access Dynamics Data Integration on behalf of the signed-in user | User |

