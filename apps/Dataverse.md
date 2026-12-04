# Dataverse
## Service Principal Names
- https://admin.services.crm17.dynamics.com/
- https://siteapi.crm2.crmlivetie.com/
- https://admin.services.crm16.dynamics.com/
- https://admin.services.crm15.dynamics.com/
- https://admin.services.crm14.dynamics.com/
- https://admin.services.crm12.dynamics.com/
- https://admin.services.crm.appsplatform.us/
- https://admin.services.crm.microsoftdynamics.us/
- https://admin.services.crm11.dynamics.com/
- https://admin.services.crm9.dynamics.com/
- https://admin.services.crm8.dynamics.com/
- https://admin.services.crm7.dynamics.com/
- https://admin.services.crm6.dynamics.com/
- https://admin.services.crm5.dynamics.com/
- https://admin.services.crm4.dynamics.com/
- https://admin.services.crm3.dynamics.com/
- https://admin.services.crm2.dynamics.com/
- https://admin.services.crm.dynamics.com/
- 00000007-0000-0000-c000-000000000000
- 00000007-0000-0000-c000-000000000000/*.crm.dynamics.com
- 00000007-0000-0000-c000-000000000000/*.crm4.dynamics.com
- 00000007-0000-0000-c000-000000000000/*.crm5.dynamics.com
- 00000007-0000-0000-c000-000000000000/*.crm2.dynamics.com
- 00000007-0000-0000-c000-000000000000/*.crm6.dynamics.com
- 00000007-0000-0000-c000-000000000000/*.crm7.dynamics.com
- 00000007-0000-0000-c000-000000000000/*.crm9.dynamics.com
- https://admin.services.crm20.dynamics.com/
- https://admin.services.crm19.dynamics.com/
- https://admin.services.crm18.dynamics.com/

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
| mcp.tools | a4c5bee6-25ff-4bb5-b926-b7eb8062ae7a | Access Dataverse MCP tools as organization users | Allows the application to access Dataverse MCP tools as organization users | User |
| user_impersonation | 78ce3f0f-a1ce-49c2-8cde-64b5c0896db4 | Access Common Data Service as organization users | Allows the application to access Common Data Service acting as users in the organization. | User |

