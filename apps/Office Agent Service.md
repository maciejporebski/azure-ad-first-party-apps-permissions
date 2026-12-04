# Office Agent Service
## Service Principal Names
- 5225545c-3ebd-400f-b668-c8d78550d776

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
| full_access_insights_service | 139857fc-9f36-48fc-b017-cb7c0d489beb | Full access to Insights service | Allow app to have Full access to Office Agent Insights service on behalf of a user | User |
| Insights.ReadWrite.All | a2e944e2-b999-46e7-9e02-047b5cd7604e | ReadWrite access to Insights service | Allow app to have Read/Write access to Office Agent Insights service on behalf of a user. | User |

