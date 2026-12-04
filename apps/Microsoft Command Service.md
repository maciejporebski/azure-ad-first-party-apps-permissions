# Microsoft Command Service
## Service Principal Names
- 19686ca6-5324-4571-a231-77e026b0e06f
- https://cdpcs.access.microsoft.com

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
| Device.Command | dc4bb181-bd34-4f04-b2a8-e1b29ce00529 | Communicate with user devices | Allows the app to launch another app or communicate with another app on a user's device on behalf of the signed-in user. | User |
| Device.Read | 139fac5f-5a43-452d-a8f6-52f4961a6c34 | Read user devices | Allows the app to read a user's list of devices on behalf of the signed-in user. | User |

