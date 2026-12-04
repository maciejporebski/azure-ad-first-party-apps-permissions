# Microsoft Customer Engagement Portal
## Service Principal Names
- https://portal.dynamics.com
- 71234da4-b92f-429d-b8ec-6e62652e50d7
- https://portal.dynamics.com/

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
| user_impersonation | cee1c397-1c76-4b11-8c2a-6fdfc988fdfc | Allow Access to Dynamics 365 Portal Service | Allow Application to Dynamics 365 Portal Service on behalf of the user | User |

