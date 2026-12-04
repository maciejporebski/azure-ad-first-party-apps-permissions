# Microsoft Storefronts
## Service Principal Names
- 28b567f6-162c-4f54-99a0-6887f387bbcc
- https://int.onerf.microsoft.com

 ## Permissions
- [Application Permissions](#application-permissions)
- [Delegated Permissions](#delegated-permissions)

## Application Permissions
Your application runs as a background service or daemon without a signed-in user.

| Role | Role Id | Display Name | Description |
|---|---|---|---|
| RUserInfo | a8bf2129-1747-4130-9a86-210f3fa3c23d | UserReadInformation | Read user data |

## Delegated Permissions
Your application needs to access the API as the signed-in user. 

| Role | Role Id | Display Name | Description | Consent Type |
|---|---|---|---|---|
| delegationUserProfile | 3435509d-a5b8-4885-ace9-37125284f2cf | Sign in and read user profile | Sign in and read user profile | User |

