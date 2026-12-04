# Microsoft Activity Feed Service
## Service Principal Names
- d32c68ad-72d2-4acb-a0c7-46bb2cf93873
- https://activity.windows.com
- https://activity.microsoft.com
- https://enterprise.activity.windows.com
- https://graph-beta.activity.windows.com
- https://graph-enterprise-beta.activity.windows.com
- https://graph.activity.windows.com
- https://graph-enterprise.activity.windows.com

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
| Notifications.ReadWrite.CreatedByApp | db27c35f-d779-4465-8439-5e952531bc12 | Deliver and modify user notifications for this app | Allows the app to create, read, update, and delete its notifications for a signed-in user. | User |
| UserActivity.Read | 7df10c2d-498f-4f3a-b137-5f12aa3d6c23 | Read all activities in the users' activity feed | Allows the app to read all the signed-in user's activities. | User |
| UserActivity.ReadWrite | d1a5758a-0428-412b-9350-2daefc1b9ef3 | Read and write all activities in the users' activity feed | Allows the app to read and report all the signed-in user's activities. | User |
| UserActivity.ReadWrite.CreatedByApp | a845b935-4601-47ba-ae1d-c703759d3f48 | Read and write app activity to users' activity feed | Allows the app to read and report the signed-in user's activity in the app.
 | User |
| UserClipboard.ReadWrite | 729ff7ad-2d71-47b7-82cd-7305c59f4a50 | Copy and paste shared clipboard items across devices | Allows the app to copy items to and paste items from the signed-in user's clipboard. | User |
| usersetting.readwrite.createdbyapp | b7754982-9c73-4ab8-99d7-436f7fd3f60d | Read and write users' app settings and preferences | Allows the app to read and write the signed-in user's settings and preferences in order to configure the app for the user. | User |
| UserSettings.Read.Reports | 968ba6f5-3e61-48c7-b909-0087891db2f9 | Read reports on user setting operations | Allows the global admin to read reports for user setting operations associated to the tenant | User |
| usersettingsecure.readwrite.createdbyapp | 54768fde-a4f9-4d4b-adfb-906b0c0538c5 | Read and write users' sensitive app settings and preferences | Allows the app to read and write the signed-in user's settings and preferences which contain sensitive personal data such as passwords in order to configure the app for the user. | User |
| UserTimelineActivity.Write.CreatedByApp | 11464e1a-a083-4f26-b411-929f8954fe50 | Write app activity to users' timeline | Allows the app to report the signed-in user's app activity information to Microsoft Timeline. | User |

