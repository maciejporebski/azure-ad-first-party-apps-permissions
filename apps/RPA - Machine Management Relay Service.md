# RPA - Machine Management Relay Service
## Service Principal Names
- https://services.mmr.microsoft.com
- aad3e70f-aa64-4fde-82aa-c9d97a4501dc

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
| Machine.ReadWrite | bac573f2-17d3-4f4c-a1ef-45747c6f1765 | User machine management | Allow the user to manage its machines in Machine Management Service | User |

