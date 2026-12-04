# Modern Workplace Customer APIs
## Service Principal Names
- c9d36ed4-91b3-4c87-b8d7-68d92826c96c
- https://mwaas-services-customerapi-prod.azurewebsites.net
- https://mwaas-services-customerapi-ppe.azurewebsites.net

 ## Permissions
- [Application Permissions](#application-permissions)
- [Delegated Permissions](#delegated-permissions)

## Application Permissions
Your application runs as a background service or daemon without a signed-in user.

| Role | Role Id | Display Name | Description |
|---|---|---|---|
| MmdAppTester.ReadWrite | 1dcf702a-7efe-47e6-961f-68634c4a4ecd | MMD Application Tester | Allows access to MMD application tester content |
| MmdDeviceEnroller.ReadWrite | 318a1541-71b6-4e1e-ab46-874e6095cdfa | Microsoft Managed Desktop Device Enroller | Allows full access to Microsoft Managed Desktop device enrollment content |
| MmdSecurityManager.ReadWrite | cc7c4bbe-899d-4d36-931e-acd7450e2257 | Microsoft Managed Desktop Security Manager | Allows full access to Microsoft Managed Desktop security content |
| MmdServiceAdmin.Read | e2b1b7fd-b461-407c-acc6-4a2f357fc161 | Microsoft Managed Desktop Service Reader | Allows read access to Microsoft Managed Desktop service content |
| MmdServiceAdmin.ReadWrite | aa1475a5-78d9-4322-af2b-8906947c76b7 | Microsoft Managed Desktop Service Administrator | Allows full access to Microsoft Managed Desktop service content |
| MmdSupport.ReadWrite | 50d736c0-5102-4a54-b3f6-95509aae4293 | Microsoft Managed Desktop Support Manager | Allows read and write access to Microsoft Managed Desktop support tools |
| MmdSupportPartner.ReadWrite | c6590ff6-a8c9-4a49-a7df-97e6a0bf8025 | MMD Support Partner | Allows full access to MMD support partner content |
| WindowsUpdates.IntuneSync.All | d5760789-170d-4f8a-aafd-a03522e38f43 | Intune Windows Updates Sync Management | Allows the application to manage synchronization of Windows Updates from Intune |

## Delegated Permissions
Your application needs to access the API as the signed-in user. 

| Role | Role Id | Display Name | Description | Consent Type |
|---|---|---|---|---|
| MWaaSDevice.Read | f1b8ecc9-3ae0-410c-b53b-23d0827c5210 | Read MWaaS Details for the device | Allows the caller to determine if this device is a mwaas managed device. | User |

