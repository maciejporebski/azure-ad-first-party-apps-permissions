# Skype Conversation Service
## Service Principal Names
- 949e58be-1de0-4aad-8538-114e9ecfe7aa
- https://api.conv.skype.com/

 ## Permissions
- [Application Permissions](#application-permissions)
- [Delegated Permissions](#delegated-permissions)

## Application Permissions
Your application runs as a background service or daemon without a signed-in user.

| Role | Role Id | Display Name | Description |
|---|---|---|---|
| api.invoke | c6f4f1aa-9cbb-4c1b-b50a-60ecad4c9c94 | api.invoke | Generic API invocation |

## Delegated Permissions
Your application needs to access the API as the signed-in user. 

| Role | Role Id | Display Name | Description | Consent Type |
|---|---|---|---|---|
| user_impersonation | c8b9a72f-20d1-4290-ab2b-b8f819580197 | Full access to MSGraph API | Allow the application full access to the MSGraph API on behalf of the signed-in user | User |

