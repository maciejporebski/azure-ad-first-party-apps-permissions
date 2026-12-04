# Skype Team Substrate connector
## Service Principal Names
- 1c0ae35a-e2ec-4592-8e08-c40884656fa5

 ## Permissions
- [Application Permissions](#application-permissions)
- [Delegated Permissions](#delegated-permissions)

## Application Permissions
Your application runs as a background service or daemon without a signed-in user.

| Role | Role Id | Display Name | Description |
|---|---|---|---|
| SubstrateIngestion.Event.Write | 2910d4aa-4fd3-4413-8fed-11bfd39bc139 | SubstrateIngestion.Event.Write | Allows the application to write events to the Substrate Ingestion Service. Used for PubSub CDT token minting. |

## Delegated Permissions
Your application needs to access the API as the signed-in user. 

| Role | Role Id | Display Name | Description | Consent Type |
|---|---|---|---|---|

