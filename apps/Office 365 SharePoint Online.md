# Office 365 SharePoint Online
## Service Principal Names
- api://00000003-0000-0ff1-ce00-000000000000
- https://microsoft.sharepoint-df.com
- 00000003-0000-0ff1-ce00-000000000000
- 00000003-0000-0ff1-ce00-000000000000/*.sharepoint.com
- https://onedrive.cloud.microsoft/

 ## Permissions
- [Application Permissions](#application-permissions)
- [Delegated Permissions](#delegated-permissions)

## Application Permissions
Your application runs as a background service or daemon without a signed-in user.

| Role | Role Id | Display Name | Description |
|---|---|---|---|
| Migration.Read.All | b7155856-e8b7-4ba1-bf43-8c9912353676 | Read access to migration data on the SharePoint admin site | Allows the app to read migration data via the SharePoint admin site without a signed-in user. |
| Migration.ReadWrite.All | dfe5a59c-77fe-436b-9a47-375a284cf302 | Read and write access to migration data on the SharePoint admin site | Allows the app to read and write migration data via the SharePoint admin site without a signed-in user. |
| OneDrive.Provision.All | 7689db6e-2939-41b4-98b7-13c05a52bcd6 | Provision OneDrive for Business drives without a signed-in user. | Allow the application to provision OneDrive for Business drives for users in the tenant, without a signed-in user. |
| SharePointCrossTenantMigration.Manage.All | 806d1b36-e37b-4f02-9c9e-a1269982b2aa | Read, write and manage Cross-Tenant migration settings and tasks | Read, write and manage Cross-Tenant migration settings and tasks, without a signed-in user |
| SharePointCrossTenantMigration.Read.All | 8cfb5122-1118-41e2-b9f2-8ab21a06c030 | Read Cross-Tenant migration settings and tasks | Read Cross-Tenant migration settings and tasks, without a signed-in user |
| SharePointTenantSettings.Read.All | e370eb8e-f9cc-499d-90cc-7da62103e4f3 | Read SharePoint and OneDrive tenant settings | Allows the application to read the tenant-level settings of SharePoint and OneDrive, without a signed-in user. |
| SharePointTenantSettings.ReadWrite.All | 85bd96b3-dd7e-44d4-94f4-47fbb58e5718 | Read and change SharePoint and OneDrive tenant settings | Allows the application to read and change the tenant-level settings of SharePoint and OneDrive, without a signed-in user. |
| Sites.FullControl.All | 678536fe-1083-478a-9c59-b99265e6b0d3 | Have full control of all site collections | Allows the app to have full control of all site collections without a signed in user. |
| Sites.Manage.All | 9bff6588-13f2-4c48-bbf2-ddab62256b36 | Read and write items and lists in all site collections | Allows the app to read, create, update, and delete document libraries and lists in all site collections without a signed in user. |
| Sites.Read.All | d13f72ca-a275-4b96-b789-48ebcc4da984 | Read items in all site collections | Allows the app to read documents and list items in all site collections without a signed in user. |
| Sites.ReadWrite.All | fbcd29d2-fcca-4405-aded-518d457caae4 | Read and write items in all site collections | Allows the app to create, read, update, and delete documents and list items in all site collections without a signed in user. |
| Sites.Selected | 20d37865-089c-4dee-8c41-6967602d4ac8 | Access selected site collections | Allow the application to access a subset of site collections without a signed in user. The specific site collections and the permissions granted will be configured in SharePoint Online. |
| SitesMetadataAdmin.Read.All | 1ee80186-f376-4677-b0be-fbad73a4a9ea | Read access to site collection metadata on the SharePoint admin site | Allows the app to read site collection metadata without a signed-in user. |
| SitesMetadataAdmin.ReadWrite.All | 6d004c19-cc42-41ea-8888-cce2fc5bd2c5 | Read and write access to site collection metadata on the SharePoint admin site | Allows the app to read and write site collection metadata without a signed-in user. |
| TenantReports.Read.All | 3cc23ca2-bb9d-42cd-9802-f792b98bac3b | Read access to tenant report data on the SharePoint admin site | Allows the app to read tenant reports via the SharePoint admin site without a signed-in user. |
| TenantReports.ReadWrite.All | e512dd2e-d13a-4816-9202-d3ef0357c7b1 | Read and write access to tenant report data on the SharePoint admin site | Allows the app to read and write tenant reports via the SharePoint admin site without a signed-in user. |
| TermStore.Read.All | 2a8d57a5-4090-4a41-bf1c-3c621d2ccad3 | Read managed metadata | Allows the app to read enterprise managed metadata and to read basic site info without a signed in user. |
| TermStore.ReadWrite.All | c8e3537c-ec53-43b9-bed3-b2bd3617ae97 | Read and write managed metadata | Allows the app to write enterprise managed metadata and to read basic site info without a signed in user. |
| User.Read.All | df021288-bdef-4463-88db-98f22de89214 | Read user profiles | Allows the app to read user profiles without a signed in user. |
| User.ReadWrite.All | 741f803b-c850-494e-b5df-cde7c675a1ca | Read and write user profiles | Allows the app to read and update user profiles and to read basic site info without a signed in user. |

## Delegated Permissions
Your application needs to access the API as the signed-in user. 

| Role | Role Id | Display Name | Description | Consent Type |
|---|---|---|---|---|
| AllSites.FullControl | 56680e0d-d2a3-4ae1-80d8-3c4f2100e3d0 | Have full control of all site collections | Allows the app to have full control of all site collections on behalf of the signed-in user. | Admin |
| AllSites.Manage | b3f70a70-8a4b-4f95-9573-d71c496a53f4 | Read and write items and lists in all site collections | Allows the app to read, create, update, and delete document libraries and lists in all site collections on behalf of the signed-in user. | User |
| AllSites.Read | 4e0d77b0-96ba-4398-af14-3baa780278f4 | Read items in all site collections | Allows the app to read documents and list items in all site collections on behalf of the signed-in user. | User |
| AllSites.Write | 640ddd16-e5b7-4d71-9690-3f4022699ee7 | Read and write items in all site collections | Allows the app to create, read, update, and delete documents and list items in all site collections on behalf of the signed-in user. | User |
| EnterpriseResource.Read | b8341dab-4143-49da-8eb9-3d8c073f9e77 | Read user project enterprise resources | Allows the app to read the current user's enterprise resources. | User |
| EnterpriseResource.Write | 2511a087-5795-4cae-9123-d5b7d6ec4844 | Read and write user project enterprise resources | Allows the app to read, create, update, and delete the current user’s enterprise resources. | User |
| Migration.Read.All | f569098d-1005-4cc6-a812-3bdccdcfbb98 | Can view migration data from the admin site | Allows the app to read migration data using the SharePoint admin site, on behalf of the signed-in user. | Admin |
| Migration.ReadWrite.All | 1a50df37-8278-4139-9af3-3b60d57dd007 | Can view and edit migration data from the admin site | Allows the app to read and write migration data using the SharePoint admin site, on behalf of the signed-in user. | Admin |
| MyFiles.Read | dd2c8d78-58e1-46d7-82dd-34d411282686 | Read user files | Allows the app to read the current user's files. | User |
| MyFiles.Write | 2cfdc887-d7b4-4798-9b33-3d98d6b95dd2 | Read and write user files | Allows the app to read, create, update, and delete the current user's files. | User |
| Project.Read | 2beb830c-70d1-4f5b-a983-79cbdb0c6c6a | Read user projects | Allows the app to read the current user's projects. | User |
| Project.Write | d75a7b17-f04e-40d9-8e35-79b949bdb891 | Read and write user projects | Allows the app to read, create, update, and delete the current users’ projects. | User |
| ProjectWebApp.FullControl | e7e732bd-932b-45c4-8ce5-40d60a7daad9 | Have full control of all ProjectWebApp site collections | Allows the app to have full control of all ProjectWebApp site collections the signed-in user. | Admin |
| ProjectWebAppReporting.Read | a4c14cd7-8bd6-4337-8e87-78623dfc023b | Read ProjectWebApp OData reporting data | Allows the app to read all OData reporting data from all ProjectWebApp site collections for the signed-in user. | User |
| SharePointCrossTenantMigration.Manage.All | 5b625b3d-65b6-4fb0-85d9-8a5aa26bdf36 | Read, write and manage Cross-Tenant migration settings and tasks | Read, write and manage Cross-Tenant migration settings and tasks, on behalf of the signed-in user | Admin |
| SharePointCrossTenantMigration.Read.All | 8d11884e-6820-4673-a5d6-64d2a68b311e | Read Cross-Tenant migration settings and tasks | Read Cross-Tenant migration settings and tasks, on behalf of the signed-in user | Admin |
| SharePointTenantSettings.Read.All | a9b72c67-36e4-4bef-b91f-dff5801f2270 | Read SharePoint and OneDrive tenant settings | Allows the application to read the tenant-level settings in SharePoint and OneDrive on behalf of the signed-in user. | Admin |
| SharePointTenantSettings.ReadWrite.All | aef0f52b-5892-4590-ae2c-d3f7928bd577 | Read and change SharePoint and OneDrive tenant settings | Allows the application to read and change the tenant-level settings of SharePoint and OneDrive on behalf of the signed-in user. | Admin |
| Sites.Search.All | 1002502a-9a71-4426-8551-69ab83452fab | Run search queries as a user | Allows the app to run search queries and to read basic site info on behalf of the current signed-in user. Search results are based on the user's permissions instead of the app's permissions. | Admin |
| Sites.Selected | 9ac4404a-0323-446d-b334-b4ae4d18b38a | Access selected site collections | Allows the app to access a subset of site collections with a signed-in user. The specific site collections and the permissions granted will be configured in SharePoint Online. | User |
| SitesMetadataAdmin.Read.All | ee5c91f0-be0b-463e-85c9-57f0514c3d29 | Can view site collection metadata from the admin site | Allows the app to read site collection metadata using the SharePoint admin site, on behalf of the signed-in user. | Admin |
| SitesMetadataAdmin.ReadWrite.All | 9aaa3660-6678-4cb8-b4b5-be92b6f4fbf0 | Can view and edit site collection metadata from the admin site | Allows the app to read and write site collection metadata using the SharePoint admin site, on behalf of the signed-in user. | Admin |
| TaskStatus.Submit | c4258712-0efb-41f1-b6bc-be58e4e32f3f | Submit project task status updates | Allows the app to submit project task status updates the signed-in user. | User |
| TenantReports.Read.All | 97533022-c395-42ce-bcf7-7d554ac912fc | Can view tenant reports from the admin site | Allows the app to read tenant reports via the SharePoint admin site, on behalf of the signed-in user. | Admin |
| TenantReports.ReadWrite.All | fb471c34-3a48-412f-969b-e2b9bc071042 | Can view and edit tenant reports from the admin site | Allows the app to read and write tenant reports via the SharePoint admin site, on behalf of the signed-in user. | Admin |
| TermStore.Read.All | a468ea40-458c-4cc2-80c4-51781af71e41 | Read managed metadata | Allows the app to read managed metadata and to read basic site info on behalf of the signed-in user. | Admin |
| TermStore.ReadWrite.All | 59a198b5-0420-45a8-ae59-6da1cb640505 | Read and write managed metadata | Allows the app to read, create, update, and delete managed metadata and to read basic site info on behalf of the signed-in user. | Admin |
| User.Read.All | 0cea5a30-f6f8-42b5-87a0-84cc26822e02 | Read user profiles | Allows the app to read user profiles and to read basic site info on behalf of the signed-in user. | Admin |
| User.ReadWrite.All | 82866913-39a9-4be7-8091-f4fa781088ae | Read and write user profiles | Allows the app to read and update user profiles and to read basic site info on behalf of the signed-in user. | Admin |

