# Password Breach Authenticator
## Service Principal Names
- bdd48c81-3a58-4ea9-849c-ebea7f6b6360
- https://passwordbreach.microsoft.com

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
| UserActivity.ReadWrite.CreatedByApp | b18873c2-aab2-4ff2-a7ba-ad28255f5d61 | UserActivity.ReadWrite.CreatedByApp | Allows the app to read and report the signed-in user's activity in the app. | User |
| UserSettings.ReadWrite.CreatedByApp | 931f381f-ba88-4f41-91dc-2f5f2e9100f7 | UserSettings.ReadWrite.CreatedByApp | Allows the app to read and write the signed-in user's settings and preferences in order to configure the app for the user. | User |
| UserSettings.ReadWrite.CreatedByApp.Secure | 77f7a708-da32-4c4e-b0d3-0861d2b4412c | UserSettings.ReadWrite.CreatedByApp.Secure | Allows the app to read and write the signed-in user's settings and preferences which contain sensitive personal data such as passwords in order to configure the app for the user. | User |

