# Log Analytics API
## Service Principal Names
- https://westus2.api.loganalytics.io
- https://westus2.api.loganalytics.io/
- https://southeastasia.api.loganalytics.io/
- https://australiasoutheast.api.loganalytics.io/
- https://westeurope.api.loganalytics.io/
- https://westcentralus.api.loganalytics.io/
- https://eastus.api.loganalytics.io/
- https://api.loganalytics.io/
- https://eastus.api.loganalytics.io
- https://westcentralus.api.loganalytics.io
- https://westeurope.api.loganalytics.io
- https://australiasoutheast.api.loganalytics.io
- https://southeastasia.api.loganalytics.io
- https://api.loganalytics.io
- ca7f3f0b-7d91-482c-8e09-c5d840d0eac5

 ## Permissions
- [Application Permissions](#application-permissions)
- [Delegated Permissions](#delegated-permissions)

## Application Permissions
Your application runs as a background service or daemon without a signed-in user.

| Role | Role Id | Display Name | Description |
|---|---|---|---|
| Data.Read | e8f6e161-84d0-4cd7-9441-2d46ec9ec3d5 | Read Log Analytics data | Allow this application to access Log Analytics data on |

## Delegated Permissions
Your application needs to access the API as the signed-in user. 

| Role | Role Id | Display Name | Description | Consent Type |
|---|---|---|---|---|
| Data.Read | e8dac03d-d467-4a7e-9293-9cca7df08b31 | Read Log Analytics data as user | Allow this application to access Log Analytics data on behalf of the user | User |

