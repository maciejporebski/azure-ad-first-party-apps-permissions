# Microsoft.MileIQ.RESTService
## Service Principal Names
- b692184e-b47f-4706-b352-84b288d2d9ee

 ## Permissions
- [Application Permissions](#application-permissions)
- [Delegated Permissions](#delegated-permissions)

## Application Permissions
Your application runs as a background service or daemon without a signed-in user.

| Role | Role Id | Display Name | Description |
|---|---|---|---|
| MDLRest.Read | 9b5904c8-49e7-4d21-81c0-118a2a9c7d81 | MDLRest.Read | Read Access To MDLRest APIs |
| MDLRest.ReadWrite | bd79113c-40b8-4608-8c47-994bf0c2853d | MDLRest.ReadWrite | Read Write Access To MDLRest APIs |

## Delegated Permissions
Your application needs to access the API as the signed-in user. 

| Role | Role Id | Display Name | Description | Consent Type |
|---|---|---|---|---|
| MDLRest.Read | 9b5904c8-49e7-4d21-81c0-118a2a9c7d81 | MDLRest.Read | Read Access To MDLRest APIs | Admin |
| MDLRest.ReadWrite | bd79113c-40b8-4608-8c47-994bf0c2853d | MDLRest.ReadWrite | Read Write Access To MDLRest APIs | Admin |

