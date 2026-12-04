# OfficeClientService
## Service Principal Names
- https://officeapps.live.com
- 0f698dd4-f011-4d23-a33e-b36416dcb1e6
- https://roaming.officeapps.live.com
- https://ols.officeapps.live.com
- https://office.microsoft.com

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
| user_impersonation | 4003e653-ac3b-43c3-af2c-a49553838842 | user_impersonation | Legacy scope used by Office Client | User |

