# OneLTI
## Service Principal Names
- https://lti.microsoft.com
- d3ee6f25-becc-4659-9bc6-bbe6af7d18e6
- https://lti.ppe.microsoft.com
- api://d3ee6f25-becc-4659-9bc6-bbe6af7d18e6
- https://lti.edu.cloud.microsoft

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
| Onelti-Internal.Read | bc26da44-e9e3-4644-abe7-d5a1d0132555 | Onelti-Internal.Read | Allows to Read the LTI Configs | User |
| Onelti-Internal.ReadWrite | b095b2e1-4e55-4c67-98b2-48377a853797 | Onelti-Internal.ReadWrite | Allows to Read and Write LTI Configs | User |

