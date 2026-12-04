# TEST-Azure API Center
## Service Principal Names
- a45c1cb0-6899-445e-8961-29576781c228
- https://azure-apicenter-int.net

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
| user_impersonation | 48f5e34f-bdfb-42e4-8da9-6519222a42ba | Access Azure API Center Data API | Allows access to the Azure API Center Data API service on behalf of the signed-in user | User |

