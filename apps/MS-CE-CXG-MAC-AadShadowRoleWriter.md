# MS-CE-CXG-MAC-AadShadowRoleWriter
## Service Principal Names
- 2f5afa01-cdcb-4707-a62a-0803cc994c60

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
| mac.mcapi.shadowrole.write | 4e373ce0-88ae-4727-9253-75e09c9b0e59 | Update MCAPI shadow role | This allows callers to update the MCAPI shadow role in AAD for MAC access. | User |

