# Substrate Conversation Intelligence Service
## Service Principal Names
- aa813f0e-407a-459d-93af-805f2bf10f33
- https://substrate.office.com/scis

 ## Permissions
- [Application Permissions](#application-permissions)
- [Delegated Permissions](#delegated-permissions)

## Application Permissions
Your application runs as a background service or daemon without a signed-in user.

| Role | Role Id | Display Name | Description |
|---|---|---|---|
| SCIS-Internal.ReadWrite | 35c8eca2-ee61-44c6-9901-4f7fb2885bba | SCIS-Internal.ReadWrite | Permissions for internal SCIS clients to call the SCIS api to receive augmentations. |
| User.Read | 0d5b3988-e793-435c-a323-771ab7a22d97 | User.Read | allows an app to read user specific augmentations from scis. |

## Delegated Permissions
Your application needs to access the API as the signed-in user. 

| Role | Role Id | Display Name | Description | Consent Type |
|---|---|---|---|---|

