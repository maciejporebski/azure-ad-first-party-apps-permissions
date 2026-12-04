# IAM Supportability
## Service Principal Names
- https://tip.dxp.aad.azure.com
- https://dxp.aad.azure.com
- https://support.iam.ad.azure.com
- a57aca87-cbc0-4f3c-8b9e-dc095fdc8978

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
| invoke | 8040cfef-0635-4aa6-b099-9f40d6866bbb | Invoke Diagnostics | Invoke Diagnostics | User |

