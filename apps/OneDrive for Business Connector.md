# OneDrive for Business Connector
## Service Principal Names
- 969ec24d-a136-4cc5-85a8-363e8cef1973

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
| ConnectorsAuth | 159e2bb2-83ca-4373-b005-54c0435a2ce8 | Connector First Party app migration | ConnectorsAuth is a special empty delegated permission designed specially for the connectors First party app migration project | User |
| File.Convert | 7c7e806d-802c-4c80-ac91-54f0012cc7db | Convert a file to another format | Grants access to convert a file to another format | User |
| File.ConvertByPath | ac28d9e0-b895-4ac9-825b-bea8c3f2e937 | Convert a file to another format by path | Grants access to convert a file to another format by path | User |
| File.Copy | dc2e745c-49c6-449b-a445-7cf030b64423 | Copy a file in OneDrive | Grants access to copy a file in OneDrive | User |
| File.CopyByPath | 2627583f-91c7-4399-b01c-a85c7c5ebbcd | Copy a file in OneDrive by path | Grants access to copy a file in OneDrive by path | User |
| File.CopyFromUrl | 5046de1f-c001-4a17-8bf0-cb7ac8fc2e4a | Upload a file from a URL to OneDrive | Grants access to upload a file from a URL to OneDrive | User |
| File.Create | 085e4c57-8580-413b-b047-c6d5a9543a0c | Create a file | Grants access to create a file | User |
| File.Create.Trigger | 5a75ef5c-c5bf-4872-82e6-2b26a105b7af | Trigger a flow when a file is created | Grants access to trigger a flow when a file is created | User |
| File.Delete | b46dfa21-f007-42a9-be9c-9b4c4fc05d63 | Delete a file | Grants access to delete a file | User |
| File.FindByPath | 6dd886e0-34fd-4926-900b-15f1c06193e7 | Find files in a folder by path | Grants access to find files in a folder by path | User |
| File.FindInFolder | 61598a24-4001-40ce-9757-4cbc4cef183d | Find files in a folder | Grants access to find files in a folder | User |
| File.Move | 90721af5-6424-4b8d-bffc-ecad52e7b83b | Move or rename a file | Grants access to move or rename a file | User |
| File.MoveByPath | 4ab73c15-d0f8-4361-ad25-3ed0a1ea425a | Move or rename a file by path | Grants access to move or rename a file by path | User |
| File.ReadContent | e72530f5-d705-4830-a8b5-7eefd35d029f | Get the content of a file | Grants access to get the content of a file | User |
| File.ReadContentByPath | 2b796fc2-5ac8-4e0d-9eb5-eb94b2bd10a7 | Get the content of a file by path | Grants access to get the content of a file by path | User |
| File.ReadMetadata | 2fbc6377-ab2b-4b36-b55f-7428a52b1ed3 | Get metadata for a file | Grants access to get metadata for a file | User |
| File.ReadMetadataByPath | 420a1dd0-99dd-456b-9907-9971bd485bc2 | Get metadata for a file by path | Grants access to get metadata for a file by path | User |
| File.ReadThumbnail | a455326a-be5d-4f4d-8423-00b4ac1de5d4 | Get the thumbnail of a file | Grants access to get the thumbnail of a file | User |
| File.Update | e91909bd-9a74-4b6d-9685-f2b208cf143c | Update a file | Grants access to update a file | User |
| File.Update.Trigger | d81a13c1-8e7d-41e9-89ea-bb789fb8dd47 | Trigger a flow when a file is modified | Grants access to trigger a flow when a file is modified | User |
| Files.Create.Trigger | 51798733-78aa-485e-9047-a191c8ffe9e4 | Trigger a flow when a file is created (properties only) | Grants access to trigger a flow when a file is created (properties only) | User |
| Files.Update.Trigger | 54b0cd4f-0abd-4f7d-a28a-133896f58623 | Trigger a flow when a file is modified (properties only) | Grants access to trigger a flow when a file is modified (properties only) | User |
| Folder.Extract | 9040604f-e030-45d3-be98-8f1484148082 | Extract an archive to a folder | Grants access to extract an archive to a folder | User |
| Folder.List | b089a51e-79d7-4fab-8a0d-527962773dd0 | List files in a folder | Grants access to list files in a folder | User |
| Folder.ListRoot | e5843f18-f40a-4caf-b368-6565f3a260b5 | List files in root folder | Grants access to list files in root folder | User |
| Operations.Execute.All | faf1f828-9bec-49ac-8b37-cc3e1f689428 | Execute all operations of OneDrive for Business connector | Grants access to execute all operations of OneDrive for Business connector | User |
| ShareLink.Create | 29b47d42-6051-4a1d-8eec-fa39f200fab4 | Create a share link for a file | Grants access to create a share link for a file | User |
| ShareLink.CreateByPath | 0cf42c78-0f02-41d3-8a05-0ff778b6ed48 | Create a share link for a file by path | Grants access to create a share link for a file by path | User |

