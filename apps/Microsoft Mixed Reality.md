# Microsoft Mixed Reality
## Service Principal Names
- https://sts.mixedreality.azure.com
- c7ddd9b4-5172-4e28-bd29-1e0792947d18

 ## Permissions
- [Application Permissions](#application-permissions)
- [Delegated Permissions](#delegated-permissions)

## Application Permissions
Your application runs as a background service or daemon without a signed-in user.

| Role | Role Id | Display Name | Description |
|---|---|---|---|
| arrtest.signin | 49b8cb69-fa3b-4f0c-a198-62506e47dba1 | arrtest.signin | Sign in to Remote Rendering service |
| mixedreality.signin | b24fe742-e2a6-4995-adbf-aba1516932c5 | Signin | Sign In to Mixed Reality Services |

## Delegated Permissions
Your application needs to access the API as the signed-in user. 

| Role | Role Id | Display Name | Description | Consent Type |
|---|---|---|---|---|
| arrtest.signin | 49b8cb69-fa3b-4f0c-a198-62506e47dba1 | arrtest.signin | Sign in to Remote Rendering service | Admin |
| mixedreality.signin | b24fe742-e2a6-4995-adbf-aba1516932c5 | Signin | Sign In to Mixed Reality Services | Admin |
| syntest.signin | 9f56f4b8-4de2-4e83-a632-45d1e4b47400 | syntest.signin | Sign in to synthetics service | User |

