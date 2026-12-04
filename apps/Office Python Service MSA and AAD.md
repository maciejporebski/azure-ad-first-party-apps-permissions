# Office Python Service MSA and AAD
## Service Principal Names
- adb31c9c-be95-4772-83a3-f5dab278e3a6
- https://officepyservice.office.net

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
| Service.Administration | 1290c14a-e39b-442e-b5f8-d01031c66fa2 | Service.Administration | Allows admin users to perform administrative tasks for Office Python Service. | User |
| Service.Functionality | 3c301e74-f6d4-4a7a-96a7-fc8bf3e03e42 | Service.Functionality | Allows access to the Office Python Service. | User |

