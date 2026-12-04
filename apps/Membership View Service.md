# Membership View Service
## Service Principal Names
- https://view.api.account.microsoft.com
- f7a2a81e-ab33-4560-a3dd-6ddca3c5ec6d
- https://profiles.view.api.account.microsoft.com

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
| Privacy.Read | 7e98fb5f-1f98-4a78-bdce-112313ec8367 | Privacy.Read | Privacy.Read | User |
| Privacy.ReadWrite | 2bcd3cb0-b52a-4bda-96ab-ab152b37f9a5 | Privacy.ReadWrite | Privacy.ReadWrite | User |
| Privacy.Write | 9fd143b9-75e8-4de2-96e1-db0c6d488a4d | Privacy.Write | Privacy.Write | User |
| Profiles.Read | 263f46c2-5901-44c6-9df5-c6133e4a8139 | Profiles.Read | Profiles.Read | User |
| Profiles.ReadConfidential | 01bfdf8c-a736-4608-b8fe-9f0ee86ab494 | Profiles.ReadConfidential | Profiles.ReadConfidential | User |
| Profiles.ReadSensitiveData | de06287e-5cca-46d1-b98e-037091cc8d5e | Profiles.ReadSensitiveData | Profiles.ReadSensitiveData | User |
| Profiles.Write | 572d94f2-3751-4f7e-b696-6fd024c88591 | Profiles.Write | Profiles.Write | User |
| Profiles.WriteConfidential | de350efd-fc38-4760-817a-5b9c4bd351c7 | Profiles.WriteConfidential | Profiles.WriteConfidential | User |
| Profiles.WriteSensitiveData | ce62035e-124b-4578-99bb-8c0fb791426d | Profiles.WriteSensitiveData | Profiles.WriteSensitiveData | User |
| Services.Read | 1f07f06f-a982-433e-8ad9-174a2937655a | Services.Read | Services.Read | User |
| Services.Write | 3f0b1e8c-2af3-4209-b151-20ef2d07df6c | Services.Write | Services.Write | User |

