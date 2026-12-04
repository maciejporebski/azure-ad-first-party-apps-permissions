# Messaging Async Media
## Service Principal Names
- 7084e364-df71-4a4a-9e8f-d375b5529913
- https://prod.asyncgw.teams.microsoft.com
- api://7084e364-df71-4a4a-9e8f-d375b5529913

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
| media.sharepoint_export | 7c326689-98b9-4df3-9809-d0d8e7d04223 | Sharepoint Export | Allows user to export documents to sharepoint | User |
| media.user_impersonation | 303bccb8-a1f5-41ba-8a07-0addbe6f1b1c | media.user_impersonation | allows full access to user's async media | User |

