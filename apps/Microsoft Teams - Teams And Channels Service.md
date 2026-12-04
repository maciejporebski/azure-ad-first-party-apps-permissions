# Microsoft Teams - Teams And Channels Service
## Service Principal Names
- https://templates.teams.microsoft.com
- b55b276d-2b09-4ad2-8de5-f09cf24ffba9

 ## Permissions
- [Application Permissions](#application-permissions)
- [Delegated Permissions](#delegated-permissions)

## Application Permissions
Your application runs as a background service or daemon without a signed-in user.

| Role | Role Id | Display Name | Description |
|---|---|---|---|
| channels.readwrite | 162b1576-a2b2-458d-b7b9-04481911b4ef | channels.readwrite | Allows the user to create channels |
| teams-internal.readwrite | 5063317c-fd8e-4efd-94b8-60a68284f8c4 | teams-internal.readwrite | Allows the user to create and manage Teams and Channels |
| teams.readwrite | 82d632fa-68b9-40ab-8c4f-f24986a057fa | Teams.ReadWrite | Allows the user to create Teams |
| teamtemplates.readwrite | fb90b455-d8cb-43db-85c7-4985d8072ed3 | teamtemplates.readwrite | Allows the user to create team templates |

## Delegated Permissions
Your application needs to access the API as the signed-in user. 

| Role | Role Id | Display Name | Description | Consent Type |
|---|---|---|---|---|
| channels.readwrite | 162b1576-a2b2-458d-b7b9-04481911b4ef | channels.readwrite | Allows the user to create channels | Admin |
| teams-internal.readwrite | 5063317c-fd8e-4efd-94b8-60a68284f8c4 | teams-internal.readwrite | Allows the user to create and manage Teams and Channels | Admin |
| teams.readwrite | 82d632fa-68b9-40ab-8c4f-f24986a057fa | Teams.ReadWrite | Allows the user to create Teams | Admin |
| teamtemplates.readwrite | fb90b455-d8cb-43db-85c7-4985d8072ed3 | teamtemplates.readwrite | Allows the user to create team templates | Admin |

