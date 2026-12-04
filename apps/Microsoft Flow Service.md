# Microsoft Flow Service
## Service Principal Names
- https://service.flow.microsoft.com/
- 7df0a125-d3be-4c96-aa54-591f83ff541c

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
| Activity.Read.All | 822a9cde-503a-472d-a530-d1dc9cd0d52b | Allow the application to read activities | Allow the application to read activities | User |
| Approvals.Manage.All | d05743e4-fb24-4dff-8a33-0f6c73c964bd | Allow the application to manage approvals | Allow the application to manage approvals | User |
| Approvals.Read.All | e9cbd5de-0031-493e-8fb1-60712d03cc8b | Allow the application to read approvals | Allow the application to read approvals | User |
| Flows.Install | 561fec17-2fca-4137-9017-13a131fd77e5 | Install and run accessible flows | Allow the application to set up (install) and run flows the signed-in user already has access to, on their behalf. Does not allow creating or modifying flow definitions. | User |
| Flows.Manage.All | 30b2d850-00c3-4802-b7ae-ece9af9de5c6 | Allow the application to manage flows | Allow the application to create and edit flows | User |
| Flows.Read.All | e45c5562-459d-4d1b-8148-83eb1b6dcf83 | Allow the application to read flows | Allow the application to read flows | User |
| Flows.Read.Plans | 0b575251-2c95-46df-bc75-c8c43e6b7116 | Allow the application read only permission for flow | Allow the application read only permission for flow | User |
| Flows.Write.Plans | 27c61d54-eb42-4315-8793-6e5715a19746 | Allow applications to write plans | Allow applications to write plans | User |
| User | 44d8c55c-9ffc-4546-883e-9041b5bb0b01 | Access Microsoft Flow as signed in user | Access Microsoft Flow as signed in user | Admin |

