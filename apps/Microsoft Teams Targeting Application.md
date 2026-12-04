# Microsoft Teams Targeting Application
## Service Principal Names
- api://botid-8e14e873-35ba-4720-b787-0bed94370b17
- 8e14e873-35ba-4720-b787-0bed94370b17

 ## Permissions
- [Application Permissions](#application-permissions)
- [Delegated Permissions](#delegated-permissions)

## Application Permissions
Your application runs as a background service or daemon without a signed-in user.

| Role | Role Id | Display Name | Description |
|---|---|---|---|
| user_impersonation | 624f9f4a-11f4-4eb6-a0a7-645ef535bac7 | Have full access to the Microsoft Teams Targeting Application | Allow application full access to the Microsoft Teams Targeting Application on behalf of the signed-in user |

## Delegated Permissions
Your application needs to access the API as the signed-in user. 

| Role | Role Id | Display Name | Description | Consent Type |
|---|---|---|---|---|
| user_impersonation | 624f9f4a-11f4-4eb6-a0a7-645ef535bac7 | Have full access to the Microsoft Teams Targeting Application | Allow application full access to the Microsoft Teams Targeting Application on behalf of the signed-in user | Admin |

