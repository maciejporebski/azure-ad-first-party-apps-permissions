# Windows Notification Service
## Service Principal Names
- 04436913-cf0d-4d2a-9cc6-2ffe7f1d3d1c
- https://wns.windows.com/

 ## Permissions
- [Application Permissions](#application-permissions)
- [Delegated Permissions](#delegated-permissions)

## Application Permissions
Your application runs as a background service or daemon without a signed-in user.

| Role | Role Id | Display Name | Description |
|---|---|---|---|
| wns.connect | 2b0781fd-fd34-4a97-a950-a510bf11993e | Connect your device to Windows Notification Service | Allows the app to connect to Windows Notification Service, and receive notifications for this app or device. |

## Delegated Permissions
Your application needs to access the API as the signed-in user. 

| Role | Role Id | Display Name | Description | Consent Type |
|---|---|---|---|---|
| wns.connect | 2b0781fd-fd34-4a97-a950-a510bf11993e | Connect your device to Windows Notification Service | Allows the app to connect to Windows Notification Service, and receive notifications for this app or device. | Admin |

