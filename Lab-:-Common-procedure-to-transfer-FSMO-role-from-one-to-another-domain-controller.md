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