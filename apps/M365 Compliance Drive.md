# M365 Compliance Drive
## Service Principal Names
- api://cedebc57-38a2-4f0a-8472-dfcbba5b04c6
- cedebc57-38a2-4f0a-8472-dfcbba5b04c6

 ## Permissions
- [Application Permissions](#application-permissions)
- [Delegated Permissions](#delegated-permissions)

## Application Permissions
Your application runs as a background service or daemon without a signed-in user.

| Role | Role Id | Display Name | Description |
|---|---|---|---|
| SecurityCompliance.ComplianceDrive.Internal.Management | 8ead70b9-4918-4fd5-9ae8-47defb88d0e4 | SecurityCompliance.ComplianceDrive.Internal.Management | This allows app access to ComplianceDrive management APIs. |

## Delegated Permissions
Your application needs to access the API as the signed-in user. 

| Role | Role Id | Display Name | Description | Consent Type |
|---|---|---|---|---|
| SecurityCompliance.ComplianceDrive.Internal.Management | 8ead70b9-4918-4fd5-9ae8-47defb88d0e4 | SecurityCompliance.ComplianceDrive.Internal.Management | This allows app access to ComplianceDrive management APIs. | Admin |

