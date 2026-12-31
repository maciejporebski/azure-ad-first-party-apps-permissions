# OfficeHome
## Service Principal Names
- 4765445b-32c6-49b0-83e6-1d93765276ca
- https://www.office.com/v2
- https://www.microsoft365.com/v2
- https://m365.go.microsoft/v2
- https://m365.cloud.microsoft/v2
- https://ccm.mobile.m365.svc.cloud.microsoft/v2
- https://copilot.cloud-dev.microsoft/v2
- https://copilot.cloud.microsoft/v2
- https://m365copilotapp.svc.cloud.microsoft
- https://conv-afd.copilot.com/v2
- https://copilot.com/v2
- https://www.copilot.com/v2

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
| M365Copilot.Read.All | 9d578ee9-8845-4fe4-aa88-6d1b98e630fe | Access for the Microsoft 365 Copilot App Service | Allows the Microsoft 365 Copilot App Service to read user and organizational data | Admin |
| MDCPP.ALL | 84209b7a-870e-4100-a31f-9cb8073c7616 | Read user's WXP/document files on your behalf. | Allows the app to read your WXP documents/files on your behalf. | Admin |
| OfficeHome.All | ba98c014-cdc1-4cf9-b9ea-d248f8154ba5 | OfficeHome.All | Default access for OfficeHome. | Admin |
| Shopping.Search | 4cd48253-7472-4702-baec-56c7da6b3eb4 | Copilot Shopping search | Allows Copilot Shopping to search products on behalf of the signed-in user | User |

