# Azure Media Services
## Service Principal Names
- https://armrp.media.azure.net/
- 374b2a64-3b6b-436b-934c-b820eacca870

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
| access_media_service | 59f34ebf-a919-4365-9cc3-00193275099c | Access azure media service as signed-in user | Azure media service API allows creating, modifying, viewing & deleting of media assets | User |

