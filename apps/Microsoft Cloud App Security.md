# Microsoft Cloud App Security
## Service Principal Names
- 05a65629-4c1b-48c1-a78b-804c4abdd4af

 ## Permissions
- [Application Permissions](#application-permissions)
- [Delegated Permissions](#delegated-permissions)

## Application Permissions
Your application runs as a background service or daemon without a signed-in user.

| Role | Role Id | Display Name | Description |
|---|---|---|---|
| discovery.manage | f6e78c1a-b9c7-42d3-b067-220689a7a2e9 | discovery.manage | Manage discovery alerts, reports, apps, and other related information |
| discovery.read | e9aa7b67-ea0d-435b-ab36-592cd9b23d61 | discovery.read | View discovery alerts, reports, apps, and other related information |
| investigation.manage | a832eaa3-0cfc-4a2b-9af1-27c5b092dd40 | investigation.manage | Manage alerts, activities, policies, and other investigation-related information |
| investigation.read | 83bc8d83-2679-44ef-b813-d5f556fc4474 | investigation.read | View alerts, activities and policies |
| settings.manage | cb792285-1541-416c-a581-d8ede4ebc219 | settings.manage | Manage all settings |
| settings.read | 8e41f311-31d5-43aa-bb79-8fd4e14a8745 | settings.read | View all settings |

## Delegated Permissions
Your application needs to access the API as the signed-in user. 

| Role | Role Id | Display Name | Description | Consent Type |
|---|---|---|---|---|
| discovery.manage | f6e78c1a-b9c7-42d3-b067-220689a7a2e9 | discovery.manage | Manage discovery alerts, reports, apps, and other related information | Admin |
| discovery.read | e9aa7b67-ea0d-435b-ab36-592cd9b23d61 | discovery.read | View discovery alerts, reports, apps, and other related information | Admin |
| investigation.manage | a832eaa3-0cfc-4a2b-9af1-27c5b092dd40 | investigation.manage | Manage alerts, activities, policies, and other investigation-related information | Admin |
| investigation.read | 83bc8d83-2679-44ef-b813-d5f556fc4474 | investigation.read | View alerts, activities and policies | Admin |
| settings.manage | cb792285-1541-416c-a581-d8ede4ebc219 | settings.manage | Manage all settings | Admin |
| settings.read | 8e41f311-31d5-43aa-bb79-8fd4e14a8745 | settings.read | View all settings | Admin |

