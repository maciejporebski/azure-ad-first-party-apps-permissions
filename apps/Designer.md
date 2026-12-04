# Designer
## Service Principal Names
- 5e2795e3-ce8c-4cfb-b302-35fe5cd01597
- https://designerappservice.officeapps.live.com
- api://botid-5e2795e3-ce8c-4cfb-b302-35fe5cd01597
- api://designer.microsoft.com/botid-5e2795e3-ce8c-4cfb-b302-35fe5cd01597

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
| access_as_user | 49e9993f-5203-457a-86fe-68e8947d3568 | Teams can access the user’s profile | Allows Teams to call the app’s web APIs as the current user | User |
| designerappservice.all | e970b718-219a-49c7-9638-92a5e4f81fa4 | designerappservice.all | this allows user to access designer app service | User |

