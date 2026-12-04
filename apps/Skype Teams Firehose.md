# Skype Teams Firehose
## Service Principal Names
- https://webhook.infra.gov.teams.microsoft.us
- https://webhook.infra.dod.teams.microsoft.us
- https://webhook.gcc.teams.microsoft.com
- https://firehose.teams.microsoft.com
- cdccd920-384b-4a25-897d-75161a4b74c1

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
| notification_read | 91d6f071-cbcb-48b9-baba-557f0f1f41aa | notification.read | read notifications | User |

