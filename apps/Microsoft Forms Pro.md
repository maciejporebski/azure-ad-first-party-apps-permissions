# Microsoft Forms Pro
## Service Principal Names
- 19dd5b37-d116-48cb-90d2-4aa56696cba1
- https://formspro.microsoft.com/
- https://formspro.microsoft.com

 ## Permissions
- [Application Permissions](#application-permissions)
- [Delegated Permissions](#delegated-permissions)

## Application Permissions
Your application runs as a background service or daemon without a signed-in user.

| Role | Role Id | Display Name | Description |
|---|---|---|---|
| formspro.read | 2dd42f8b-039e-4204-a54c-d31e4e5af48d | formspro.read | Allow users to read |

## Delegated Permissions
Your application needs to access the API as the signed-in user. 

| Role | Role Id | Display Name | Description | Consent Type |
|---|---|---|---|---|
| formspro.forms.read | 9bbbaebe-3829-48ed-be0f-170e0cb48875 | View user's forms | Allows the app user to view forms for the signed-in user. | User |
| formspro.forms.readwrite | 739e4c01-f873-4067-bc2e-af74ec002a52 | View and modify user's forms | Allows the app user to view and modify forms for the signed-in user. | User |
| formspro.invites.read.all | be4c34cf-0311-4099-9812-0f26864fc28c | View invites of user’s forms | Allows the app user to view forms invites for the signed-in user. | User |
| formspro.invites.readwrite | 71d35e44-342e-4ef2-b849-ae75139235ca | Create and modify invites for user | Allows the app user to create and modify invites for user for the signed-in user. | User |
| formspro.read | 2dd42f8b-039e-4204-a54c-d31e4e5af48d | formspro.read | Allow users to read | Admin |
| formspro.responses.read.all | 4f9c3b22-a132-4e65-a232-166a31f7f8ff | View responses of user’s forms | Allows the app user to view forms responses for the signed-in user. | User |
| formspro.responses.readwrite | 60edb25a-5399-4edf-8d34-db609010e7d8 | Submit responses for user | Allows the app user to submit form responses for the signed-in user. | User |

