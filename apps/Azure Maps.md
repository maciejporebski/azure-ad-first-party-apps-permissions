# Azure Maps
## Service Principal Names
- https://atlas.microsoft.com/
- ba1ea022-5807-41d5-bbeb-292c7e1cf5f6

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
| user_impersonation | 1c3162b4-de12-4eb3-b521-088e4e2d6915 | Access Azure Maps | Allow the application to access Azure Maps on behalf of the signed-in user. | User |

