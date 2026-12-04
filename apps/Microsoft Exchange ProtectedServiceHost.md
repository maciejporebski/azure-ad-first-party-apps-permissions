# Microsoft Exchange ProtectedServiceHost
## Service Principal Names
- 51be292c-a17e-4f17-9a7e-4b661fb16dd2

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
| PSH.BasicAuth.SignOn | 0d018b64-5344-4335-89f9-2814e4f9d886 | PSH.BasicAuth.SignOn | Allows the app to have the same access to mailboxes as the signed-in user. | User |

