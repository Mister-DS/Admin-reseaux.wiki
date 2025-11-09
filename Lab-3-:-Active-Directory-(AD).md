# Proxmox Clustering and SAN

**Author** : Nathan Colson, Arnaud Vandermeulen and Simon Dierickx

**Date** : 08/11/2025


***

## Introduction

In this lab, we will continue from our initial setup to build a high-availability Proxmox cluster. This involves connecting our two Proxmox servers so they function as a single entity and configuring shared storage to allow for advanced features like live migration.


## Infrastructure Overview

The diagram below illustrates the target network infrastructure you will build. 

## Core Concepts

### What is a Active Directory ? 

Active Directory is a directory service from Microsoft used to manage Windows domain networks. It acts as a central database, storing information about network resources like users, computers, printers, and groups. This service purpose two things : 

* **Authentication :** It's used to proving who you are
* **Authorization :** It's used to know, what are you allowed to do after you are in.

### The Importance of Active Directory 

A Active directory is use, to centralized control over our entire network. With that, the admin can manage everything from one central location. That's the brain of the network.

## Some Definition : 
* **Schema Master :** That's the responsible for modifications made into the Active Directory. For all domain controllers in the forest. Changes are replicated to other domain controllers in the forest.
* **Domain Naming Master :** That's the responsible to add or delete domains and partitions throughout the forest. And also renaming of a domain.

* **RID Master :** That's an object of Active Directory that can be authenticated or to which access rights can be assigned (a user, computer, ...) is called a _security principal_. If the connection to the RID master is lost, DC can continue to create security principals until their reserve is exhausted.
* **PDC Emulator :** This role gives more responsibility to DC : 
> Password change : password replication is subject to specific rules. The PDC Emulator acts as the central point for password synchronization.
> GPO modification (Group Policy Object) and DFS administration (Distributed File System) are preferably don on the PDC Emulator.
> Manages compatibility wich NT4 domains.
> Master of times : The other DCs synchronize their clocks with the PDC Emulator, and the PDC clocks need to be perfect. 
* **Infrastructure Master :** Responsible for updating objects in one domain that are linked to objects in another domain in the forest.
* **SYSVOL :** It's a shared folder accessible to domain users that will be created automatically on the DC.


## Prerequisites

Before start the Lab, we need some space because after we need to put large ISOs. For that, we can : 

* Remove ZFS storage space on disk
* To add new storage, create a directory on the hypervisor itself and then define it at the Datacenter level.

### 1. Installation Windows 

We begin by installing two VMs on the hypervisor 1 (hyps2201). We installed two Vms with Windows Server. One will play the role of a server and the other will be a client workstation. These two VMs must be in separate subnets. 

Two VMs : 

<img width="338" height="408" alt="image" src="https://github.com/user-attachments/assets/403d4535-c576-4bec-8b54-f85bd6a3eeb7" />

1. To separate two VMs subnets, we need to create another Vlan to include a new VMs : 

To create VMs is identical to the one and detailed in our [Lab 1: Installation and discovery of the Proxmox hypervisor](https://github.com/Mister-DS/Admin-reseaux/wiki/Lab-1:-Installation-and-discovery-of-the-Proxmox-hypervisor#vlan-configuration-validation-).

<img width="1269" height="423" alt="image" src="https://github.com/user-attachments/assets/44bea83e-c40d-48aa-91a2-53f38882311c" />

2. We need to give an IP address to new VLAN :
<img width="1229" height="817" alt="image" src="https://github.com/user-attachments/assets/a2f04a5e-c012-41b3-8665-9a7d297b8127" />

3. We select an image to set up the Windows server : 
<img width="1095" height="617" alt="image" src="https://github.com/user-attachments/assets/c5b2cbc2-ee1a-4a93-b4d3-d6db41b2799e" />

4. An select location ton install the server and the driver to show hardware :
<img width="1095" height="617" alt="image" src="https://github.com/user-attachments/assets/a7a7cb61-c94d-4743-b46e-a81353979aa5" />

<img width="1095" height="617" alt="image" src="https://github.com/user-attachments/assets/26ae711e-be79-4a68-b824-dbb05390a249" />

### That's all interfaces we have after the Lab : 
<img width="1229" height="468" alt="image" src="https://github.com/user-attachments/assets/792e10f1-dab1-4984-bdbd-1f406dbaa09e" />

### 2. Installation of a Domain controller 

When you initialize your Windows server, the server is in _stand-alone_ mode. He doesn't have a domain. If one exist, he can join him on _member server_. The first step is to give a static IP address. This operation can convert the server to a domain controller. After give an IP, we need to give a name before activate Active Directory. 

**Before give an IP :**
<img width="881" height="354" alt="image" src="https://github.com/user-attachments/assets/9a02c1c4-e866-46a7-8a75-fadf5b109138" />

**Give IP :**

<img width="406" height="413" alt="image" src="https://github.com/user-attachments/assets/8aee3341-15ad-4831-add2-f832d32d1d33" />

1. After give an IP and rename the server, we need to install _Active Directory Domain System_. Verify, all the management tools are selected. An Active Directory depends on the DNS service ton function. It's recommended to install the "DNS Server" on all domain controllers.

Final installation : 

<img width="688" height="493" alt="image" src="https://github.com/user-attachments/assets/82fab1d1-67fa-459c-9b04-1b2e3c1ab178" />

The role is installed but not activated : 

<img width="341" height="391" alt="image" src="https://github.com/user-attachments/assets/f1779402-d3fc-4b63-9548-f4f3c586e851" />

2. After the installation, we created a new forest. But for a new forest, we don't have the choice we need to activate the DNS server and Global Catalog (GC), and it cannot be made into a RODC(read-only domain controller). 

3. We need to choose a password for "Active Directory Restore Mode". It's just used, if we have a serious problem on the server. For example, if the local database of users is not working or delete, and the domain controller doesn't work, this password, is the only way to connect to the server to try to resolve the problem.

4. After that, for compatibility reason, we need to give a name to NetBIOS : 
<img width="657" height="475" alt="image" src="https://github.com/user-attachments/assets/0c897cf5-950b-4fc2-a4e3-3a1b11b8e8ee" />

5. Try the DNS with command into CLI `dcdiag` : 
<img width="886" height="276" alt="image" src="https://github.com/user-attachments/assets/c66ad300-0503-454d-83a2-7c541e9b304c" />

<img width="825" height="497" alt="image" src="https://github.com/user-attachments/assets/8294caa9-91e5-49e6-899f-4ec85bd8b50e" />

6. We can choose the location of system directory used by Active Directory. _Database Folder_ & _Log Folder_ indicate where the files that make up the Active Directory database will be stored.

7. Check about the DNS and the DHCP : 
<img width="1096" height="620" alt="image" src="https://github.com/user-attachments/assets/d270aa2d-157b-4aec-8746-a240e83e081c" />

<img width="1096" height="620" alt="image" src="https://github.com/user-attachments/assets/9ee3189f-4f1d-43dd-a963-099deeddb4e3" />

### 3. Managing AD with the ADUC Console : 

1. In the server Manager of your Windows server, frome the `Tools` menu, open the `Active Directory Users and Computers` console. This console, is used to manage objects, users and computers. 
<img width="643" height="445" alt="image" src="https://github.com/user-attachments/assets/a73bb69e-153e-4f99-95ec-f2e64b6da4b1" />

2. We need to create a new user, and add his name : 
<img width="391" height="355" alt="image" src="https://github.com/user-attachments/assets/b57b42c5-7c4f-433a-8a6c-945a36297df5" />

And we can create some groups or add a user to a group : 

<img width="391" height="355" alt="image" src="https://github.com/user-attachments/assets/7e84b5fb-053c-4298-9ab3-363369e92430" />

<img width="402" height="261" alt="image" src="https://github.com/user-attachments/assets/65ad73d6-6631-41e3-8494-90a8d6e2dc67" />














