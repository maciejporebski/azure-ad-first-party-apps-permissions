# Microsoft Teams Admin Gateway Service
## Service Principal Names
- https://tags.gov.teams.microsoft.us
- https://tags.teams.microsoft.com
- 78462efa-e271-409c-a90b-ce3fbd93538a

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
| microsoftteamsadmingatewayservice.read | 82a867c2-d419-4a39-8f7e-9fb20308559b | microsoftteamsadmingatewayservice.read | gives read access to Teams Admin Gateway Service | Admin |
| microsoftteamsadmingatewayservice.readwrite | 4c2ccd32-715b-4c64-868d-02f09529f08c | MicrosoftTeamsAdminGatewayService.ReadWrite | gives read-write access to Teams Admin Gateway Service | Admin |

