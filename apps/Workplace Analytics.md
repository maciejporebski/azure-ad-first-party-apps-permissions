# Workplace Analytics
## Service Principal Names
- 9d827643-d003-4cca-9dc8-71213a8f1644
- https://api.orginsights.viva.office.com
- https://api.gcc.orginsights.viva.office.com
- https://api.analysis.insights.svc.cloud.microsoft
- https://api.gcc.analysis.insights.svc.cloud.microsoft
- https://api.analysis.insights.svc.cloud.microsoft/mcp

 ## Permissions
- [Application Permissions](#application-permissions)
- [Delegated Permissions](#delegated-permissions)

## Application Permissions
Your application runs as a background service or daemon without a signed-in user.

| Role | Role Id | Display Name | Description |
|---|---|---|---|
| Administrator | 6fe3a784-1392-410c-a7ac-c85f0b2d5d54 | Administrator | Gives you access to application configuration and settings |
| Analyst | b4ff00d9-67cb-47fd-bcb4-863a827bfcfa | Analyst | Gives you full access to data (views and queries) |
| Analyst_Limited_Access | 1fc5cda6-d7b0-4e48-a67f-6f11370d73d2 | Analyst (Limited Access) | Gives you access to data views, but not queries |
| Group_Manager | d6f3e0df-a5bc-4451-a04e-eee618b8f243 | Group Manager | This allows managers to sign in and access WPA for their teams |
| Program_Manager | b28d395d-a6a4-4742-9d96-59a43030179f | Program Manager | Gives you access to manage and track programs |

## Delegated Permissions
Your application needs to access the API as the signed-in user. 

| Role | Role Id | Display Name | Description | Consent Type |
|---|---|---|---|---|
| AdministratorSettings.ReadWrite | 6d8dca19-2089-491d-bb18-4364e6dbaa24 | AdministratorSettings.ReadWrite | This allows MAC admin to fetch and save admin settings | Admin |

