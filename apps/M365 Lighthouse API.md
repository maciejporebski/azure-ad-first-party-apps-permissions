# M365 Lighthouse API
## Service Principal Names
- 4eaa7769-3cf1-458c-a693-e9827e39cc95
- api://4eaa7769-3cf1-458c-a693-e9827e39cc95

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
| access_as_user | a9f30b0a-c4c9-4b14-9fb7-8da82d471cc0 | Access M365 Lighthouse API | Allows Copilot to access the M365 Lighthouse API on behalf of the user. | Admin |

