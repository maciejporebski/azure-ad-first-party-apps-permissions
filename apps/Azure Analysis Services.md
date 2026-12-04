# Azure Analysis Services
## Service Principal Names
- 4ac7d521-0382-477b-b0f8-7e1d95f85ca2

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
| Model.ReadWrite.All | 59ef67ea-d35f-4c6d-b1ce-95468f134ccb | Read and Write all Models | The app can view and write to all models for the signed in user and models that the user has access to. | User |

