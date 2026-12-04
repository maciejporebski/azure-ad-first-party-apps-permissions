# Threat Intelligence Portal
## Service Principal Names
- 478d8d1a-326f-49da-a58e-8f576faa4b5e

 ## Permissions
- [Application Permissions](#application-permissions)
- [Delegated Permissions](#delegated-permissions)

## Application Permissions
Your application runs as a background service or daemon without a signed-in user.

| Role | Role Id | Display Name | Description |
|---|---|---|---|
| TestScope | 4769afad-8221-4aa4-b298-585824300e77 | Read and write all risky service principal information | Allows the app to read and update identity risky service principal information for all service principals in your organization, on your behalf. Update operations include dismissing risky service principals. |

## Delegated Permissions
Your application needs to access the API as the signed-in user. 

| Role | Role Id | Display Name | Description | Consent Type |
|---|---|---|---|---|
| ThreatIntelligence.Read.All | b69a4614-e6f7-466f-ba30-ae056b6bb71e | Read all Threat Intelligence Information | Allows the app to read threat intelligence information, such as indicators, observations, and articles, on behalf of the signed-in user. | Admin |

