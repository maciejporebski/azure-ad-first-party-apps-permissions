# Skype and Teams Real Time Telemetry
## Service Principal Names
- 89e9c2d3-7281-441d-922a-f067e03ba840
- https://vaacregist.rtt.teams.microsoft.com
- api://auth-5c7d4198-9ae8-49a0-863b-b24b2a90ecb1/89e9c2d3-7281-441d-922a-f067e03ba840
- api://auth-c03e9f3b-8982-4260-a58a-69f094f50347/89e9c2d3-7281-441d-922a-f067e03ba840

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
| rtt.read | 0167d9c5-bb77-4791-b5f9-15bc46a3ad00 | rtt.read | this allow user to read rtt | Admin |
| VaacUdpRegistration.ReadWrite.All | c0163c46-1d1a-4c6d-86af-6d4dbad23117 | Read and write VAAC UDP registration. | Allows the app to read and update  VAAC UDP registration. | User |

