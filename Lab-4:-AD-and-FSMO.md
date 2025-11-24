# Proxmox AD and FSMO

**Author** : Nathan Colson, Arnaud Vandermeulen and Simon Dierickx

**Date** : 23/11/2025


***

## Introduction

In this lab, we will continue from our initial setup to config a Active Directory. The goal is to install a second Active Directory, move certain files from the first AD to the second, shut it down, and observe the behavior.

## Infrastructure Overview 
The diagram below illustrates the target network infrastructure you will build.

## Core Concept 

### What is a Domain Controller : 
A domain controller is a server that responds to security authentication requests within a Windows Server domain. DC is the central repository for computers, users and security information for a domain. 

The others [Lab+ : Domain Controller (DC)](https://github.com/Mister-DS/Admin-reseaux/wiki/Lab_plus-:-Domain-Controller-(DC))

## Prerequisites

Before we start the Lab, we need to read three files and understand this content. 

* [What is a domain controller](https://www.threatdown.com/glossary/what-is-a-domain-controller/)
* [5 FSMO Roles in Active Directory](https://www.varonis.com/blog/fsmo-roles)
* [Active Directory FSMO Role in Windows](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/fsmo-roles)

And after that we need to deploy a second Domain controller, to create AD to the one detailed in our [Lab 3 : Active Directory AD)](https://github.com/Mister-DS/Admin-reseaux/wiki/Lab-3-:-Active-Directory-(AD))


## 1. Prerequisites & Infrastructure Setup

To perform FSMO role manipulations and failover tests, we expanded the infrastructure to include multiple Domain Controllers and domains, as required by the lab guidelines.

* Secondary Domain Controller (Existing Domain): We repurposed the existing Windows Client VM by installing the Active Directory Domain Services (AD DS) role. We promoted this machine (CLT-DC-01) as a secondary Domain Controller within the existing `stu22.lab` domain. This setup allows us to test FSMO role transfers and redundancy.


* Child Domain (New Domain): To satisfy the requirement of having two different domains within the same forest (necessary for the Infrastructure Master test), we deployed a new Windows Server VM (SRV-DC-02). We promoted this server as a Child Domain (e.g., child.stu22.lab), creating a multi-domain forest structure.


## 1.5. Infrastructure Deployment Steps

Here is the procedure followed to set up the required infrastructure for the lab tests.

### Action 1: Deploying the Secondary Domain Controller (CLT-DC-01)

<img width="610" height="437" alt="image" src="https://github.com/user-attachments/assets/b17cdd4c-833d-430b-957f-d0d3662461db" />


To add redundancy to the stu22.lab domain:

1. Role Installation: On the client VM, we installed the Active Directory Domain Services (AD DS) and DNS Server roles via Server Manager.

2. Promotion: We launched the promotion wizard and selected the option: "Add a domain controller to an existing domain".

3. Configuration:

    * Domain: `stu22.lab`

    * Credentials: We provided the `stu22.lab\Administrator` credentials.

   *  Options: We confirmed that the server would be a Global Catalog (GC) and a DNS server to ensure full redundancy.

<img width="581" height="421" alt="image" src="https://github.com/user-attachments/assets/efbe6b28-4508-4b7e-9926-f83ec225f0b1" />

<img width="581" height="421" alt="image" src="https://github.com/user-attachments/assets/549c63cf-e197-4a8b-82d4-b102712d9573" />


### 2: Deploying the Child Domain (SRV-DC-02)

To create a new child domain (child.stu22.lab) within the existing forest:

1. Network Configuration (Crucial Step):

    * Before starting, we configured the Preferred DNS Server of this new machine to point to the Forest Root Domain Controller (10.22.0.10).

    * Reason: This allows the new server to resolve the stu22.lab domain and contact the existing infrastructure during promotion.

2. Role Installation: We installed the AD DS and DNS Server roles.

3. Promotion: In the configuration wizard, we selected: "Add a new domain to an existing forest".

4. Configuration:

    * Domain Type: Child Domain.

    * Parent Domain: stu22.lab.

    * New Domain Name: child (resulting in child.stu22.lab).

    * Credentials: We used the Enterprise Admin credentials (stu22.lab\Administrator).
    
    
## 2. FSMO Failure Scenario: Schema Master

### 1. Scenario Setup & Actions

To test the resilience of the Active Directory infrastructure when the Schema Master role is unavailable, we performed the following steps:

* Simulating the Failure: We identified that the primary server (SRV-DC-01) held the Schema Master role with this command : `netdom query fsmo`. We shut down this Virtual Machine via the Proxmox console to simulate a critical server failure.


<img width="404" height="170" alt="image" src="https://github.com/user-attachments/assets/d5e1515a-223d-436c-b56c-7422707bd131" />


<img width="749" height="65" alt="image" src="https://github.com/user-attachments/assets/8aeb5c13-31fe-4e60-b50e-d7349656cc83" />


**Attempting Modification**

We performed the test on the secondary controller (CLT-DC-01) while the Schema Master was offline. The procedure was as follows:

* Accessing the Tool: From the Server Manager on CLT-DC-01, we opened the ADSI Edit utility located in the "Tools" menu.

    
<img width="657" height="431" alt="image" src="https://github.com/user-attachments/assets/f46cc4f4-abe0-4eda-b03f-c4032c284ce4" />


* Connecting to the Schema: In the ADSI Edit console, we right-clicked on the root node and selected "Connect to...". In the connection settings window, we selected the Schema naming context under the "Select a well known Naming Context" option.


* Selecting an Object: Once connected, the console displayed the schema objects. We navigated through the list and selected an existing attribute (for example, CN=accountExpires) to perform a test modification. We right-clicked on it and chose Properties.

<img width="345" height="303" alt="image" src="https://github.com/user-attachments/assets/5cd29540-03b5-4ee8-bca1-2d7642c626a9" />

<img width="306" height="354" alt="image" src="https://github.com/user-attachments/assets/9652f7b9-1869-4586-9275-6562ad10db3b" />


* Editing the Attribute: In the properties window, we located the description field and clicked "Edit". We entered a test value (e.g., "Test Lab 4") to simulate a schema update.

<img width="306" height="354" alt="image" src="https://github.com/user-attachments/assets/01ac2dd5-c2fd-4861-b3a6-0a290ae932d4" />


### 2. Observations and Analysis

**Q: What do you see?** When attempting to apply the changes in ADSI Edit, the operation failed immediately. We received an error message stating: "Operation failed. Error code: 0x202b. A referral was returned from the server."

<img width="312" height="157" alt="image" src="https://github.com/user-attachments/assets/0d51fa27-7571-4ca7-9461-be683a803a8b" />


**Q: Why can't schema changes be made?** 

The operation failed because the Schema Master is the only Domain Controller in the entire forest that has a read-write copy of the Schema partition.

* When we tried to write to the schema on CLT-DC-01, it recognized that it only had a read-only copy.

* It attempted to redirect (send a "referral") our request to the actual Schema Master (SRV-DC-01).

* Since SRV-DC-01 was powered off, the connection failed, and the modification could not be processed .


## 3. FSMO Failure Scenario: Domain Naming Master

### 1. Scenario Setup & Actions

This scenario tests the impact of losing the Domain Naming Master role , which is responsible for adding or removing domains within the forest.

* Simulating the Failure: The primary Domain Controller (SRV-DC-01), which holds this role (along with the others), remained powered off from the previous test.

* Attempting Modification: We logged into the secondary controller (CLT-DC-01) and used the Active Directory Domains and Trusts console to attempt a forest-level modification (simulating the addition of a domain or modifying forest trusts).

### 2. Execution Steps

We attempted to perform the administrative task using the following procedure:

1. Opening the Management Console: On the secondary server CLT-DC-01, we navigated to Server Manager > Tools and launched Active Directory Domains and Trusts.


2. Initiating a Forest-Level Action: To trigger the role check, we right-clicked on the root node ("Active Directory Domains and Trusts") and attempted to access configuration options, such as "Raise Forest Functional Level" or managing domain trusts.


3. Observing the Failure: The tool attempted to contact the operations master to validate the request. Since the server was offline, the action was blocked immediately.

<img width="321" height="144" alt="image" src="https://github.com/user-attachments/assets/d4f40227-8827-402b-aa30-94ba3c70048a" />


### 3. Observations and Analysis

**Q: What do you see?** 

We received an error message preventing us from proceeding. Interestingly, the error did not explicitly name the "Domain Naming Master" but stated: "You cannot modify domain or trust information because a Primary Domain Controller (PDC) emulator cannot be contacted."

**Q: Why does the creation (or management) of the new domain fail?** 

The failure occurs for two connected reasons:

* Role Unavailability: Adding a domain requires the Domain Naming Master to ensure the new domain name is unique across the forest. Since SRV-DC-01 is offline, this validation is impossible.

* PDC Dependency: The management tool (Domains and Trusts) tries to contact the PDC Emulator first to ensure it has the most up-to-date view of the domain list. Since SRV-DC-01 holds both the Domain Naming Master and the PDC Emulator roles, the tool fails at the initial connection step, reporting the PDC error first.


## 4. FSMO Failure Scenario: RID Master

### 1. Scenario Setup & Actions

This scenario tests the impact of losing the RID (Relative ID) Master role, which is responsible for allocating unique identifiers to objects within the domain.

* Simulating the Failure: The primary controller (SRV-DC-01), holding the RID Master role, remained powered off.

* Action Performed: We logged into the secondary controller (CLT-DC-01) and attempted to create 10 new user accounts consecutively to test if the creation process would be blocked.

### 2. Execution Steps

We performed the bulk creation of users using the following steps:

1. Accessing the User Management Tool: On CLT-DC-01, we opened Active Directory Users and Computers (ADUC).

<img width="608" height="408" alt="image" src="https://github.com/user-attachments/assets/f4752463-2932-4a4a-9db2-3e12d58e5529" />


2. Creating the First User: We navigated to our specific Organizational Unit (e.g., Lab_Users), right-clicked, and selected New > User. We created the first test account (testuser1) and set a password.

<img width="331" height="287" alt="image" src="https://github.com/user-attachments/assets/d4bd359e-1e1f-4dfd-b187-7b473944edbd" />


3. Repeating the Process: We repeated this operation 9 more times, creating testuser2 through testuser10.

<img width="331" height="287" alt="image" src="https://github.com/user-attachments/assets/4f6f1873-2435-43af-be1e-651066e91b33" />

<img width="331" height="287" alt="image" src="https://github.com/user-attachments/assets/aa415347-2654-4ced-88dd-e5c509c845d4" />

<img width="331" height="287" alt="image" src="https://github.com/user-attachments/assets/25b2bad6-b4fb-42e0-92f9-e0e694f5a692" />

<img width="331" height="287" alt="image" src="https://github.com/user-attachments/assets/58907217-6104-480b-85b3-288f7a6fa587" />

<img width="304" height="207" alt="image" src="https://github.com/user-attachments/assets/2ac85bde-edfc-4708-a844-c3cc07bf79c7" />


### 3. Observations and Analysis

**Q: What do you see?** 

Contrary to the previous scenarios, no error occurred. We successfully created all 10 user accounts without any interruption or warning messages.

**Q: Why might new users fail to create? (and why did it work now?)** 

The creation succeeded because of the RID Pool mechanism:

* **Why it worked:** The RID Master does not issue an ID for every single user creation in real-time. Instead, it allocates a large "pool" of RIDs (usually 500 at a time) to each Domain Controller. Our secondary server (CLT-DC-01) already had a local pool of RIDs stored in its database. Since we only consumed 10 RIDs, we were well within our available limit.

* **When it would fail:** The failure would only occur if we exhausted the local pool (e.g., after creating ~500 users). At that point, CLT-DC-01 would attempt to contact the RID Master to request a new pool. Since SRV-DC-01 is offline, that request would fail, and only then would we be unable to create new objects .


## 5. FSMO Failure Scenario: PDC Emulator

### 1. Scenario Setup & Actions

This scenario tests the impact of losing the PDC (Primary Domain Controller) Emulator, which plays a critical role in password management and time synchronization .

* Simulating the Failure: The primary controller (SRV-DC-01), holding the PDC Emulator role, remained powered off.

* Action Performed: We logged into the secondary controller (CLT-DC-01) and attempted to reset a user account password to verify if the operation would be blocked or delayed.

### 2. Execution Steps

We performed the password reset using the following procedure:

1. Selecting a User: In the Active Directory Users and Computers console on CLT-DC-01, we located one of our test users (e.g., testuser1).


2. Resetting the Password: We right-clicked the user account and selected "Reset Password...". We entered a new password and unchecked "User must change password at next logon" for the purpose of this test.


3. Applying the Change: We clicked OK to commit the change.

### 3. Observations and Analysis

**Q: What do you see?** 

The operation appeared to be successful. We received a standard confirmation message: "The password for testuser1 has been changed." No error message was displayed to the administrator.

**Q: Why might password changes fail? (The hidden failure)**

While the password was successfully updated on the local server (CLT-DC-01), a critical background process failed:

* **Role of the PDC:** Normally, when a password is changed on any DC, it sends an immediate "urgent replication" update to the PDC Emulator. This ensures that if the user tries to log in immediately on a different server, the new password is recognized .

* **The Impact:** Since the PDC (SRV-DC-01) is offline, this urgent replication failed. The new password currently exists only on CLT-DC-01.

**Conclusion:** The failure is not in setting the password, but in propagating it. If the user attempted to log in via a third Domain Controller immediately after this change, their login would **fail** because that controller would not yet know about the update.


## 6. FSMO Failure Scenario: Infrastructure Master

### 1. Scenario Setup & Actions

This scenario tests the role of the Infrastructure Master, which is responsible for updating references to objects (phantoms) when they are moved between different domains within the forest .

* Infrastructure: We used our multi-domain forest consisting of the parent domain (stu22.lab) and the child domain (child.stu22.lab) created earlier.

* Simulating the Failure: The primary controller (SRV-DC-01), holding the Infrastructure Master role, remained powered off.

* Action Performed: We logged into the secondary controller (CLT-DC-01) and attempted to move a user object from the parent domain to the child domain.

### 2. Execution Steps

We attempted the cross-domain move using the following procedure:

1. Preparation: In Active Directory Users and Computers (ADUC) on CLT-DC-01, we created a specific test user named UserToMove inside the stu22.lab domain.

<img width="609" height="436" alt="image" src="https://github.com/user-attachments/assets/2a5862d4-6647-41c8-a7ef-91ddfad49f50" />

2. Initiating the Move: We right-clicked the user object and selected "Move...".

3. Attempting to Select Destination: In the "Move" dialog box, we attempted to browse the forest to locate the destination container in the child domain (child.stu22.lab).

### 3. Observations and Analysis

**Q: What do you see?** The operation could not be completed. The "Move" dialog failed to list the other domains in the forest, or returned an error indicating the server was not operational. We were unable to select child.stu22.lab as a destination.

**Q: Why might references to moved objects not be updated correctly? (Theoretical Analysis)**

* **The Immediate Failure (PDC):** The move operation failed to even start because SRV-DC-01 was offline. Besides being the Infrastructure Master, it is also the PDC Emulator. Cross-domain moves require the PDC to coordinate the transfer; since it was down, the process was blocked.

* **The Infrastructure Master Role:** Theoretically, if the move had succeeded while the Infrastructure Master was down, the "phantom references" would not have been updated.

* **Explanation:** If UserToMove was a member of a group in the old domain, that group would point to a "phantom" ID. The Infrastructure Master is responsible for updating this ID to the user's new location . Without it, the group membership would remain broken (pointing to a non-existent object).

*Note: In our lab environment, this impact is mitigated because all our Domain Controllers are also Global Catalogs (GC), which allows them to resolve these references locally without needing the Infrastructure Master.*


## FSMO

We explain this procedure [here](https://github.com/Mister-DS/Admin-reseaux/wiki/Lab-:-Common-procedure-to-transfer-FSMO-role-from-one-to-another-domain-controller)