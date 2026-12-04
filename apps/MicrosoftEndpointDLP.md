# MicrosoftEndpointDLP
## Service Principal Names
- https://securitycenter.onmicrosoft.com/MicrosoftEndpointDLP/
- https://securitycenter.onmicrosoft.com/MicrosoftEndpointDLP
- c98e5057-edde-4666-b301-186a01b4dc58

 ## Permissions
- [Application Permissions](#application-permissions)
- [Delegated Permissions](#delegated-permissions)

## Application Permissions
Your application runs as a background service or daemon without a signed-in user.

| Role | Role Id | Display Name | Description |
|---|---|---|---|
| Device.Read | f89ec176-467b-452a-a2eb-7144ac6aa9cc | Read device profiles | Allows the app to read device profiles. |

## Delegated Permissions
Your application needs to access the API as the signed-in user. 

| Role | Role Id | Display Name | Description | Consent Type |
|---|---|---|---|---|
| Device.Read | 60b235bc-7419-4bde-8dda-c6d389fde4bc | Read device profiles | Allows the app to read device profiles. | Admin |

