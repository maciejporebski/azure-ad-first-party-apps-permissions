# App Protection
## Service Principal Names
- https://M365AppProtectionEncypt.outlook.com/usage.read.all
- c6e44401-4d0a-4542-ab22-ecd4c90d28d7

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
| readwrite.all | b60947b2-b022-4f01-bb00-0b7de4a1fe15 | Manage AppG API resources | Allows the app to create, read, update, and delete AppG API resources. | Admin |
| usage.read.all | c9742cae-d7c1-4b54-a641-5f676846a768 | usage.read.all | this allows user to read app usage in the organization. Requires admin consent | Admin |

