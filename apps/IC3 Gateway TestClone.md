# IC3 Gateway TestClone
## Service Principal Names
- https://ic3-testing.teams.office.com
- 55bdc56c-2b15-4538-aa37-d0c008c8c430
- https://ic3-non-cae-testing.teams.office.com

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
| Media.ReadWrite.All | 67ba8dc6-51b8-40a0-8698-18e37c3af185 | Media.ReadWrite.All | Allows Teams services to access IC3 media services | User |
| Messaging.ReadWrite.All | a92fc7a2-69b7-4fc5-a88d-0e83e81e9aa4 | Messaging.ReadWrite.All | Allows Teams services to access IC3 messaging services | User |
| Presence.ReadWrite.All | 82987c10-ac16-48d3-b669-d36aeb2dc107 | Presence.ReadWrite.All | Allows Teams services to access IC3 presence services | User |
| Teams.AccessAsUser.All | c7732f40-4b7c-448a-aa2b-2362e39c34f6 | Teams.AccessAsUser.All | Allows Teams services to access IC3 services | User |

