# Azure Machine Learning Services
## Service Principal Names
- https://ml.azure.us
- https://ml.azure.com
- 18a66f5f-dbdf-4c17-9dd7-1634712a9cbe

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
| user_impersonation | 1a7925b5-f871-417a-9b8b-303f9f29fa10 | user_impersonation | Consent for Azure Machine Learning Service | User |

