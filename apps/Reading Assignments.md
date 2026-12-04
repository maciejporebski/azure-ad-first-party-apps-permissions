# Reading Assignments
## Service Principal Names
- https://ppe.speakerprogress.edu.svc.cloud.microsoft
- https://speakerprogress.edu.svc.cloud.microsoft
- https://ppe.learningactivities.edu.cloud.microsoft
- https://learningactivities.edu.cloud.microsoft
- https://readingprogress.edu.svc.cloud.microsoft
- https://readingprogress.edu.svc.cloud.dev.microsoft
- https://ppe.readingprogress.edu.svc.cloud.microsoft
- https://readingprogress.microsoft.com
- https://readingprogress.ppe.microsoft.com
- https://readingprogress.int.microsoft.com
- https://edu-readingassignments.cloudapp.azure.com
- https://edu-readingassignments-ci.cloudapp.azure.com
- https://edu-readingassignments-int.cloudapp.azure.com
- https://edu-readingassignments-ppe.cloudapp.azure.com
- https://edu-readingassignments-prod.cloudapp.azure.com
- https://edu-readingassignments-ci.westus2.cloudapp.azure.com
- https://edu-readingassignments-int.westus2.cloudapp.azure.com
- https://edu-readingassignments-ppe.westus2.cloudapp.azure.com
- https://edu-readingassignments-prod.westus2.cloudapp.azure.com
- 22d27567-b3f0-4dc2-9ec2-46ed368ba538
- https://edu-readingassignments-prod.eastus2.cloudapp.azure.com
- https://edu-readingassignments-int2.westus2.cloudapp.azure.com
- https://localhost:50443

 ## Permissions
- [Application Permissions](#application-permissions)
- [Delegated Permissions](#delegated-permissions)

## Application Permissions
Your application runs as a background service or daemon without a signed-in user.

| Role | Role Id | Display Name | Description |
|---|---|---|---|
| ReadingAssignments.ReadWrite | a577a7fd-1007-45d9-89fc-49e2c0851d0a | ReadingAssignments.ReadWrite | Allows reading and writing of reading assignment data. |

## Delegated Permissions
Your application needs to access the API as the signed-in user. 

| Role | Role Id | Display Name | Description | Consent Type |
|---|---|---|---|---|
| LearningActivities.ReadWrite | fbbb4b08-457d-479b-b90b-de1c068ffd03 | Read and Write Learning Activities | Allows reading and writing of learning activities data. | User |
| ReadingAssignments.ReadWrite | a577a7fd-1007-45d9-89fc-49e2c0851d0a | ReadingAssignments.ReadWrite | Allows reading and writing of reading assignment data. | Admin |

