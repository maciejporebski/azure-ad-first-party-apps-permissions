# Microsoft Azure Batch
## Service Principal Names
- ddbf3205-c6bd-46ae-8127-60eb93363864
- https://batch.core.windows.net/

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
| user_impersonation | 635ced16-958c-4230-8508-ac2c509d94c6 | Access Azure Batch Service | Allow the application to access the Azure Batch Service API on behalf of the signed-in user. | User |

