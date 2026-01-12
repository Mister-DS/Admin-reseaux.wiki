# General procedure to transfer FSMO roles from a domain controller to another

## Prerequisites

- Your account must be a member of the Enterprise Admins group, the Domain Admins group and Schema Admins group
- Your Active directory is operational and free from replication errors

***

## Transfer Schema master role

1. Run this command inside of a powershell 👍 

`Move-ADDirectoryServerOperationMasterRole -Identity <TargetServer> -OperationMasterRole SchemaMaster`

replace <TargetServer> with the name of the domain controller that you want to transfer the role to.


2. When the command is prompted, type `Yes` or `Y` to confirm the transfer 


3. To confirm the transfer you can run this command :

`Get-ADDomainController -Identity <TargetServer> | Select-Object OperationMasterRoles`

Do not forget to replace <TargetServer> with the actual name of the targeted server !


If the whole process didn't work try to add `-Force` to the transfer command to seize the role and move it to a functional domain controller.

## Transfer Domain Naming Master role

1. Run this command inside of a powershell

`Move-ADDirectoryServerOperationMasterRole -Identity <TargetServer> -OperationMasterRole DomainNamingMaster`

replace <TargetServer> with the name of the domain controller that you want to transfer the role to.


2. When the command is prompted, type `Yes` or `Y` to confirm the transfer 


3. To confirm the transfer you can run this command :

`Get-ADDomainController -Identity <TargetServer> | Select-Object OperationMasterRoles`

Do not forget to replace <TargetServer> with the actual name of the targeted server !


If the whole process didn't work try to add `-Force` to the transfer command to seize the role and move it to a functional domain controller.

## Transfer PDC Emulator role

1. Run this command inside of a powershell

`Move-ADDirectoryServerOperationMasterRole -Identity <TargetServer> -OperationMasterRole PDCEmulator`

replace <TargetServer> with the name of the domain controller that you want to transfer the role to.


2. When the command is prompted, type `Yes` or `Y` to confirm the transfer 


3. To confirm the transfer you can run this command :

`Get-ADDomainController -Identity <TargetServer> | Select-Object OperationMasterRoles`

Do not forget to replace <TargetServer> with the actual name of the targeted server !


If the whole process didn't work try to add `-Force` to the transfer command to seize the role and move it to a functional domain controller.

## Transfer RID Master role

1. Run this command inside of a powershell

`Move-ADDirectoryServerOperationMasterRole -Identity <TargetServer> -OperationMasterRole RIDMaster`

replace <TargetServer> with the name of the domain controller that you want to transfer the role to.


2. When the command is prompted, type `Yes` or `Y` to confirm the transfer 


3. To confirm the transfer you can run this command :

`Get-ADDomainController -Identity <TargetServer> | Select-Object OperationMasterRoles`

Do not forget to replace <TargetServer> with the actual name of the targeted server !


If the whole process didn't work try to add `-Force` to the transfer command to seize the role and move it to a functional domain controller.

## Transfer Infrastructure Master role

1. Run this command inside of a powershell

`Move-ADDirectoryServerOperationMasterRole -Identity <TargetServer> -OperationMasterRole InfrastructureMaster`

replace <TargetServer> with the name of the domain controller that you want to transfer the role to.


2. When the command is prompted, type `Yes` or `Y` to confirm the transfer 


3. To confirm the transfer you can run this command :

`Get-ADDomainController -Identity <TargetServer> | Select-Object OperationMasterRoles`

Do not forget to replace <TargetServer> with the actual name of the targeted server !


If the whole process didn't work try to add `-Force` to the transfer command to seize the role and move it to a functional domain controller.




Active Directory uses a "Multi-Master" model for most tasks, but 5 specific tasks require a single authoritative server to avoid conflicts. These are the FSMO roles.

## 1. Forest-Wide Roles
*There is only **one** of each for the entire Active Directory Forest.*

| Role Name | Description | Impact if Unavailable |
| :--- | :--- | :--- |
| **Schema Master** | Controls all updates and modifications to the Active Directory schema (the database structure/definitions). | You cannot modify the schema (e.g., you cannot install Exchange Server or raise the functional level). |
| **Domain Naming Master** | Controls the addition or removal of domains within the forest. Ensures domain names are unique. | You cannot add or remove domains in the forest. |

---

## 2. Domain-Wide Roles
*There is **one** of each inside **every** domain in the forest.*

| Role Name | Description | Impact if Unavailable |
| :--- | :--- | :--- |
| **PDC Emulator** | Acts as the time source for the domain, handles urgent password changes, and manages Group Policy edits. | Users may experience login failures due to password delays. Time synchronization issues may occur across the domain. |
| **RID Master** | Allocates pools of unique IDs (RIDs) to all Domain Controllers to ensure every object (User, PC) has a unique SID. | You cannot create new objects (users, computers) once the DC runs out of its local RID pool (usually ~500 IDs). |
| **Infrastructure Master** | Responsible for updating references to objects in other domains (e.g., a user from Domain A in a group in Domain B). | "Phantom" references (cross-domain group memberships) will not update correctly. *Note: Less critical if all DCs are Global Catalogs.* |