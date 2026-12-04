# Dynamics 365 Viva Sales
## Service Principal Names
- api://perf.vivasales.dynamics.com/4787c7ff-7cea-43db-8d0d-919f15c6354b
- api://perf.vivasales.dynamics.com/botid-c4c77a47-d52d-42ba-99ba-db92391fa85e
- api://partnerfre.vivasales.dynamics.com/4787c7ff-7cea-43db-8d0d-919f15c6354b
- api://partnerfre.vivasales.dynamics.com/botid-0d2ebec4-5894-455b-92d8-34ace77d3506
- api://sg.vivasales.dynamics.com/0c9c6d7b-0ccd-4dbd-96d4-9a7985e2f396
- api://fre.vivasales.dynamics.com/0c9c6d7b-0ccd-4dbd-96d4-9a7985e2f396
- api://vivasales.dynamics.com/0c9c6d7b-0ccd-4dbd-96d4-9a7985e2f396
- api://research.vivasales.dynamics.com/4787c7ff-7cea-43db-8d0d-919f15c6354b
- api://research.vivasales.dynamics.com/botid-4882a6fd-4824-48d5-9357-2542e9310baf
- api://demolt.vivasales.dynamics.com/botid-f236ff88-3eed-4956-beab-ede3593ed43c
- api://sg.vivasales.dynamics.com/botid-f97b724b-5779-4a3c-aa7f-b9e438c78826
- api://demolt.vivasales.dynamics.com/4787c7ff-7cea-43db-8d0d-919f15c6354b
- api://sg.vivasales.dynamics.com/4787c7ff-7cea-43db-8d0d-919f15c6354b
- api://vivasales.dynamics.com/botid-2ac7db0e-bd8b-4b00-a166-05ced71e4cd5
- api://fre.vivasales.dynamics.com/botid-42e07d43-6d64-456a-a2ac-1af63d30411e
- api://fre.vivasales.dynamics.com/4787c7ff-7cea-43db-8d0d-919f15c6354b
- api://vivasales.dynamics.com/4787c7ff-7cea-43db-8d0d-919f15c6354b
- 4787c7ff-7cea-43db-8d0d-919f15c6354b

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
| access_as_user | 030ecff8-f6dd-4406-a014-0cce6836cf54 | Office can act as the user | Enable Office to call the add-in's web APIs with the same rights as the current user. | User |

