# Microsoft To-Do Business Connector
## Service Principal Names
- ef1e3bba-b59c-45c6-93dd-c7fc96e274e3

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
| List.AllLists.List | d5065a7e-193a-4ad7-8824-40f94d5cb8e5 | List all to-do lists (v2) | Grants access to list all to-do lists (v2) | User |
| List.CreateV2 | b28c0761-9857-40cc-bd70-27abfafc1b86 | Create a new to-do list (v2) | Grants access to create a new to-do list (v2) | User |
| List.Delete | 86c5f115-f10e-484d-bd70-815c079f4641 | Delete a to-do list | Grants access to delete a to-do list | User |
| List.ReadV2 | 16df669b-4577-4a2b-b4f0-715b475f3a73 | Read a specific to-do list (v2) | Grants access to read a specific to-do list (v2) | User |
| List.Update | 2c466a32-43ef-4ac9-a8e9-eb923badbd4c | Update a to-do list | Grants access to update a to-do list | User |
| Operations.Execute.All | 9832ead6-4b59-4973-91b1-fb837e602c47 | Execute all operations of Todo connector | Grants access to execute all operations of Todo connector | User |
| Todo.CreateInList.TriggerV2 | 68a9c15c-a204-4c87-a58e-f1986d8e5522 | Trigger on new to-do created in a specific list (v2) | Grants access to trigger on new to-do created in a specific list (v2) | User |
| Todo.CreateV3 | 7a42c172-93fb-45f3-b573-ead922978f81 | Create a to-do (v3) | Grants access to create a to-do (v3) | User |
| Todo.DeleteV2 | a6bee2b9-5196-499f-809a-17bf871eca7e | Delete a to-do (v2) | Grants access to delete a to-do (v2) | User |
| Todo.Details.ReadV3 | d855279b-ecd7-42ef-b7e6-40a0e5d0fad1 | Read a to-do (v3) | Grants access to read a to-do (v3) | User |
| Todo.ListTodos.ListV2 | b1e05924-c973-4c06-abbd-7fcc2fb7ad63 | List to-dos in a specific list (v2) | Grants access to list to-dos in a specific list (v2) | User |
| Todo.UpdateInList.TriggerV2 | c99078ce-0d48-482d-b2d3-79e200a182dd | Trigger on to-do updated in a specific list (v2) | Grants access to trigger on to-do updated in a specific list (v2) | User |
| Todo.UpdateV2 | 3c8836db-9fec-41ea-9c67-1981ff6fb0be | Update a to-do (v2) | Grants access to update a to-do (v2) | User |

