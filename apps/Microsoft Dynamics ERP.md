# Microsoft Dynamics ERP
## Service Principal Names
- 00000015-0000-0000-c000-000000000000/*.dynamics.com
- 00000015-0000-0000-c000-000000000000
- https://usnconeboxax1aos.cloud.onebox.dynamics.com
- https://erp.dynamics.com
- https://erp.dynamics.com/mcp
- https://usnconeboxax1aos.cloud.onebox.dynamics.com/mcp

 ## Permissions
- [Application Permissions](#application-permissions)
- [Delegated Permissions](#delegated-permissions)

## Application Permissions
Your application runs as a background service or daemon without a signed-in user.

| Role | Role Id | Display Name | Description |
|---|---|---|---|
| Connector.FullAccess | add75854-3691-457b-84bc-76bc249f1b6f | Access Dynamics Connector Service APIs | Allows the application access to Microsoft Connector Service APIs as an app |

## Delegated Permissions
Your application needs to access the API as the signed-in user. 

| Role | Role Id | Display Name | Description | Consent Type |
|---|---|---|---|---|
| AX.FullAccess | 6397893c-2260-496b-a41d-2f1f15b16ff3 | Access Dynamics AX online as organization users | Allows the application to access all Microsoft Dynamics AX service endpoints | User |
| CustomService.FullAccess | ad8b4a5c-eecd-431a-a46f-33c060012ae1 | Access Dynamics AX Custom Service | Allows the application to access all Microsoft Dynamics custom service APIs | User |
| mcp.tools | ca7b9cd2-83c3-4428-9317-3ac5aafe84f8 | Access Microsoft Dynamics AX MCP tools as organization users | Allows the application to access Microsoft Dynamics AX MCP tools as organization users | User |
| Odata.FullAccess | a849e696-ce45-464a-81de-e5c5b45519c1 | Access Dynamics AX data | Allows the application to access Microsoft Dynamics AX as user or an app | User |

