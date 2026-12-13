# Agent 365
## Service Principal Names
- 59eca866-2f46-40b8-96ff-63f663121ef9
- https://agentxppe.microsoft.com
- https://agentx.microsoft.com
- api://59eca866-2f46-40b8-96ff-63f663121ef9
- https://gcc.agentx.microsoft.com

 ## Permissions
- [Application Permissions](#application-permissions)
- [Delegated Permissions](#delegated-permissions)

## Application Permissions
Your application runs as a background service or daemon without a signed-in user.

| Role | Role Id | Display Name | Description |
|---|---|---|---|
| A365Registry.Read.All | 60d2fe22-8a5e-4583-a679-4baa944dbaa2 | Read all A365 registry data | Allows the app to read all A365 registry data. |
| A365Registry.ReadWrite.All | 88eaef90-36a1-472a-9c74-79292d335744 | Read and write all A365 registry data | Allows the app to read and write all A365 registry data. |

## Delegated Permissions
Your application needs to access the API as the signed-in user. 

| Role | Role Id | Display Name | Description | Consent Type |
|---|---|---|---|---|
| A365Registry.Read.All | 8b6b59f5-f7c6-408a-8df5-a31de442e915 | Read all A365 registry data | Allows the app to read all A365 registry data on behalf of the signed-in user. | Admin |
| A365Registry.ReadWrite.All | 85eebcd8-4e2b-42de-bd39-5d7ba492b5ba | Read and write all A365 registry data | Allows the app to read and write all A365 registry data on behalf of the signed-in user. | Admin |
| AgentX.Access | 698232ed-e9f5-492e-8e0e-5c34378767a7 | Allows the user access to the AgentX APIs | Allows the user access to AgentX APIs. | User |

