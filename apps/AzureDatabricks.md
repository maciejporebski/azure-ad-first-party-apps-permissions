# AzureDatabricks
## Service Principal Names
- https://azuredatabricks.net/
- 2ff814a6-3304-4ab8-85cb-cd0e6f879c1d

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
| user_impersonation | 739272be-e143-11e8-9f32-f2801f1b9fd1 | user_impersonation | allows the user to have full access to Azure Databricks | User |

