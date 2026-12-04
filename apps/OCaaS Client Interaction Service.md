# OCaaS Client Interaction Service
## Service Principal Names
- https://clients.config.office.net/
- c2ada927-a9e2-4564-aae2-70775a2fa0af
- https://clients.config.gcc.office.com/
- https://clients.config.office.net
- https://clients.config.gcc.office.net/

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
| UserPolicies.Read | 7e204991-dcdd-4986-9ff0-d058192184d7 | Read policies for the user | This policy allows the user to read policies applicable | User |
| UserPolicies.ReadWrite | 857ba34d-369c-4a02-89ae-83e98336ec02 | This scope allows user to read and write user policies. | This scope allows user to read and write user policies. | User |

