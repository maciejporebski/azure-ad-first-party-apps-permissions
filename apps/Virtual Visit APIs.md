# Virtual Visit APIs
## Service Principal Names
- https://vvms.teams.microsoft.com
- 5cfe643a-dd84-4d45-834d-c8d659a72a48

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
| VirtualAppointment.Read | c042b433-c4b7-4d03-b6d2-572e9fc88104 | VirtualAppointment.Read | Allows application to read your Virtual Appointment. | Admin |
| VirtualAppointment.ReadWrite | c838682d-90d2-4e5e-b51e-76b11d9e74cb | VirtualAppointment.ReadWrite | Allows application to create, update, delete your Virtual Appointment | Admin |

