# Office 365 Enterprise Insights
## Service Principal Names
- https://insights.office.net/
- f9d02341-e7aa-456d-926d-4a0ca599fbee
- https://accessibilityreport.office.net/

 ## Permissions
- [Application Permissions](#application-permissions)
- [Delegated Permissions](#delegated-permissions)

## Application Permissions
Your application runs as a background service or daemon without a signed-in user.

| Role | Role Id | Display Name | Description |
|---|---|---|---|
| EnterpriseInsights.ReadWrite.All | e36263dd-a5a9-488a-9fb6-8efc97320e2b | Manage all Enterprise Insight data | Allows the app to read, update, delete and perform actions on Enterprise Insights data, without a signed-in user. |
| Inventory.ReadWrite.All | b2734fa3-8dfe-40a9-bdab-1e1901202739 | Manage all Inventory data | Allows the app to read, update, delete and perform actions on Inventory data, without a signed-in user. |

## Delegated Permissions
Your application needs to access the API as the signed-in user. 

| Role | Role Id | Display Name | Description | Consent Type |
|---|---|---|---|---|

