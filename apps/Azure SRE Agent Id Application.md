# Azure SRE Agent Id Application
## Service Principal Names
- a1c42e17-82a8-41a5-906d-3eaca8b54607
- api://a1c42e17-82a8-41a5-906d-3eaca8b54607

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
| access_agent | 5ee8208e-6e27-46c7-bae9-394789cc3c93 | Access agent | Allow the application to access the agent on behalf of the signed-in user. | User |

