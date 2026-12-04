# PushChannel
## Service Principal Names
- https://pushchannel.1drv.ms
- https://pushchanneldf.1drv.ms
- 4747d38e-36c5-4bc3-979b-b0ef74df54d1

 ## Permissions
- [Application Permissions](#application-permissions)
- [Delegated Permissions](#delegated-permissions)

## Application Permissions
Your application runs as a background service or daemon without a signed-in user.

| Role | Role Id | Display Name | Description |
|---|---|---|---|
| PushChannel.ReadWrite.All | 898f9f5d-bf7c-4bf5-97ed-39cda772c50a | Connect to PushChannel | Allows the user to connect to PushChannel for Fluid applications |

## Delegated Permissions
Your application needs to access the API as the signed-in user. 

| Role | Role Id | Display Name | Description | Consent Type |
|---|---|---|---|---|
| PushChannel.ReadWrite.All | 898f9f5d-bf7c-4bf5-97ed-39cda772c50a | Connect to PushChannel | Allows the user to connect to PushChannel for Fluid applications | Admin |

