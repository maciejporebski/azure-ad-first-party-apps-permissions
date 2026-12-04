# Microsoft Mesh Services
## Service Principal Names
- 3016d0ce-47cc-4005-b11d-5fcabb1b643d
- https://collab.mixedreality.azure.com
- https://collab.mixedreality.microsoft.com
- api://avatars.mesh.microsoft.com/3016d0ce-47cc-4005-b11d-5fcabb1b643d
- api://avatars-preview.mesh.microsoft.com/3016d0ce-47cc-4005-b11d-5fcabb1b643d
- api://avatars-selfhost.mesh.microsoft.com/3016d0ce-47cc-4005-b11d-5fcabb1b643d
- api://meshavatars.sdf.cdn.office.net/3016d0ce-47cc-4005-b11d-5fcabb1b643d
- api://res-sdf.cdn.office.net/3016d0ce-47cc-4005-b11d-5fcabb1b643d
- api://res.cdn.office.net/3016d0ce-47cc-4005-b11d-5fcabb1b643d
- api://mesh.public.onecdn.static.microsoft/3016d0ce-47cc-4005-b11d-5fcabb1b643d
- api://mesh.df.onecdn.static.microsoft/3016d0ce-47cc-4005-b11d-5fcabb1b643d
- api://local.teams.office.com/3016d0ce-47cc-4005-b11d-5fcabb1b643d

 ## Permissions
- [Application Permissions](#application-permissions)
- [Delegated Permissions](#delegated-permissions)

## Application Permissions
Your application runs as a background service or daemon without a signed-in user.

| Role | Role Id | Display Name | Description |
|---|---|---|---|
| Mesh.Profile.Read.All | b2b967b5-2ba8-46a1-ae66-62f1d92b0fec | View all users' Microsoft Mesh profile info | The app, on its own behalf, will be able to see the mixed reality profile info - including avatars, settings, and content shared via Mesh - of all users in the organization. |
| Mesh.Sessions.Join.OwnedBy | fb832cfd-dc5e-4751-9d39-2b35e2983a88 | Participate in immersive virtual spaces created by the app | The app, on its own behalf and not associated with a user profile, will be able to join shared virtual spaces that it has created. |
| Mesh.Sessions.Manage.OwnedBy | 7d38ddce-467a-4477-bc86-4e2d842c638e | Create and manage virtual spaces that users can join, using Microsoft Mesh | The app, on its own behalf and not associated with a user profile, will be able to create and manage shared virtual spaces, that users of the app in the organization can join using audio, video, or avatars. |

## Delegated Permissions
Your application needs to access the API as the signed-in user. 

| Role | Role Id | Display Name | Description | Consent Type |
|---|---|---|---|---|
| access_as_user | 00680ded-8ec2-4f5d-ac7c-2ee4039dd9c2 | Access as current user. | Access as current user. Needed for Teams SSO | User |
| Mesh.Immersive.Manage | 21932f36-3192-4d60-b3e2-19a5053e69ac | Create Immersive Events that users can join. | The app will be able to create Immersive Events on behalf of the signed-in user. | User |
| Mesh.Privacy.Update | 77cacdad-bd54-4e87-92ca-c67379cd07e6 | Update the user's Microsoft Mesh privacy settings | The app will be able to update if and how others can find the signed-in user across apps that use Mesh. Updates made by the app will apply across the user's Mesh profile, even when they log in to other Mesh-enabled apps. | User |
| Mesh.Profile.Read | 2067caf1-b0c4-4dd1-8de5-83a9f43cf257 | View the user's Microsoft Mesh profile info and sign them in to Mesh services | The app will be able to see the signed-in user's mixed reality profile info including avatars, contacts, settings, and content shared via Mesh. Use of this app is subject to the Mesh terms and privacy policy found at mesh.com | User |
| Mesh.Profile.ReadWrite | 34bd6d86-87b1-4baa-8a71-0207179fa43b | View and update the user's Microsoft Mesh profile info and sign them in to Mesh services | The app will be able to see and change the signed-in user's mixed reality profile info including avatars, contacts, settings, and content shared via Mesh. Use of this app is subject to the Mesh terms and privacy policy found at mesh.com | User |
| Mesh.Sessions.Join | efd9a9a1-6a6b-4aa9-80f3-d0b360a93299 | Participate in immersive virtual spaces created by the user, by others, or by the app using the user | Using the signed-in user's Mesh profile, the app can join shared virtual spaces created by users of the app. The app may use the user's audio and video so that they can communicate with others. If the user uses a 3D avatar on supported hardware, the app may use the user's microphone, camera, and head, face, hand, and eye tracking sensor input to power their avatar. Learn more at privacy.mesh.com | User |
| Mesh.Sessions.Manage | 1c5c2b59-a1d3-4a56-9815-ee85a57ede4b | Create virtual spaces that users can join, using Microsoft Mesh | The app will be able to create shared virtual spaces on behalf of the signed-in user that other users of the app can join using audio, video, or avatars. This permission will only apply for sessions created by the app. | User |

