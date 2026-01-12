# Proxmox Active Directory

**Author** : Nathan Colson, Arnaud Vandermeulen and Simon Dierickx

**Date** : 08/11/2025


***

## Introduction

In this lab, we will continue from our initial setup to build a Active Directory. This involves connecting our two Proxmox servers so they function as a single entity and configuring shared storage to allow for advanced features like live migration.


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
* **NTP :** Network Time Protocol client in Windows is a built-in service, known as the Windows Time service. Its main job is to automatically synchronize your computer's system clock with an accurate time source.


## Prerequisites

Before start the Lab, we need some space because after we need to put large ISOs. For that, we can : 

* Remove ZFS storage space on disk
* To add new storage, create a directory on the hypervisor itself and then define it at the Datacenter level.

### 1. Installation Windows 

We begin by installing two VMs on the hypervisor 1 (hyps2201). We installed two Vms with Windows Server. One will play the role of a server and the other will be a client workstation. These two VMs must be in separate subnets. 

Two VMs : 

<img width="338" height="408" alt="image" src="https://github.com/user-attachments/assets/403d4535-c576-4bec-8b54-f85bd6a3eeb7" />

To separate two VMs subnets, we need to create another Vlan to include a new VMs :

To create VMs is identical to the one and detailed in our [Lab 1: Installation and discovery of the Proxmox hypervisor](https://github.com/Mister-DS/Admin-reseaux/wiki/Lab-1:-Installation-and-discovery-of-the-Proxmox-hypervisor#vlan-configuration-validation-).

<img width="1269" height="423" alt="image" src="https://github.com/user-attachments/assets/44bea83e-c40d-48aa-91a2-53f38882311c" />

We need to give an IP address to new VLAN : <img width="1229" height="817" alt="image" src="https://github.com/user-attachments/assets/a2f04a5e-c012-41b3-8665-9a7d297b8127" />

Configuring the VM with Windows and VirtIO Drivers

<img width="1095" height="617" alt="image" src="https://github.com/user-attachments/assets/c5b2cbc2-ee1a-4a93-b4d3-d6db41b2799e" />

When creating the VM in Proxmox, we attach the Windows Server installation ISO.

However, as specified in the lab document, Windows does not natively have the drivers for Proxmox's high-performance virtual hardware (VirtIO). We must therefore attach a second ISO, virtio-win.iso, which contains these essential drivers.


Manually Loading Drivers During Installation

When it's time to install Windows, we get to the disk selection screen. As expected, no hard drive is visible because the driver is missing.

<img width="1095" height="617" alt="image" src="https://github.com/user-attachments/assets/a7a7cb61-c94d-4743-b46e-a81353979aa5" />

To solve this problem:

We click on "Load Driver".

We browse to the second CD drive (the one containing virtio-win.iso).

We select the correct driver for the disk controller (e.g., the vioscsi driver).

Once the driver is loaded, the 50GB virtual hard drive appears, and we can continue the installation.

<img width="1095" height="617" alt="image" src="https://github.com/user-attachments/assets/26ae711e-be79-4a68-b824-dbb05390a249" />

Important note: We had to repeat a similar operation after Windows was installed. The virtual network card ("Ethernet Controller") was also not recognized. We had to go into the Device Manager to manually install the network driver (e.g., NetKVM) from the same virtio-win.iso.

That's all interfaces we have after the Lab :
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

3. After that, we need to rename the device to differentiate them.

### Client : 
<img width="355" height="414" alt="image" src="https://github.com/user-attachments/assets/3525cb49-b32c-495e-a315-5fa37ee81603" />

<img width="355" height="414" alt="image" src="https://github.com/user-attachments/assets/f4edbdec-765c-456d-892f-e7a114e83cff" />

and give an IP to the client : 

<img width="355" height="414" alt="image" src="https://github.com/user-attachments/assets/79b8a3a9-c32a-4980-9643-704427af8b12" />

4. Try and apply the domain to the client device : 

In this part, we configure the Active Directory and as the DNS Server and we try the domain : 

<img width="808" height="317" alt="image" src="https://github.com/user-attachments/assets/9f6cc199-69e1-4e30-a2ee-22f6039468f0" />

In this picture we add the domain to the client devices and we give an username and password to give an access with permission to our domain 
<img width="624" height="378" alt="image" src="https://github.com/user-attachments/assets/64f742c2-2c26-475f-8b1a-7ac04d2e9e1c" />

And the confirmation the device is in the domain 
<img width="373" height="222" alt="image" src="https://github.com/user-attachments/assets/9c9b5dbd-e7d3-4c23-9713-ca8b294a1b72" />

5. In the ADUC, you can see your new device and the next step is to moove the device into you computer directory : 

<img width="586" height="363" alt="image" src="https://github.com/user-attachments/assets/c9bfd6e1-4c9c-416e-a2b2-9235bc4b766f" />

6. Check if you can connect to the client workstation with your user account create before.
<img width="652" height="507" alt="image" src="https://github.com/user-attachments/assets/589243e1-72cb-4f86-9c14-01906e327e21" />


### 3. Domain Management : 

1. In the Group Policy Management you can see and manage your forest, and on the forest > domains > stu22.lab, you can see your information like : 

* Precedence 
* GPO 
* Location 
* GPO Status 
* WIMI Filter

<img width="650" height="471" alt="image" src="https://github.com/user-attachments/assets/349d75f8-1cd5-4081-a4f8-0c7ccaed3ee0" />

<img width="650" height="471" alt="image" src="https://github.com/user-attachments/assets/66b2d09b-135a-4250-a945-308a1b9db229" />

2. If you want to edit your GPO, you need to go into Group Policy Management, selected your forest > preference > right click > edit, and you arrived in Group Policy Management Editor 

<img width="650" height="471" alt="image" src="https://github.com/user-attachments/assets/63f6a842-8ab8-4980-b155-b31b57a0780e" />

3. You can Enabled/Disabled the password complexity, for that you go on _computer configuration_ > _Policies_ > _Windows Settings_ > _Security Settings_ > _Account_ > _Password_

<img width="650" height="471" alt="image" src="https://github.com/user-attachments/assets/d28577d1-8528-4cb0-b26b-b77c6f43e254" />

<img width="650" height="471" alt="image" src="https://github.com/user-attachments/assets/d9b6b5c5-77c0-402a-a6cc-f3ca7fe9d42f" />

4. You can create a new GPO into your domain to create a new Domain NTP Service: 
<img width="539" height="394" alt="image" src="https://github.com/user-attachments/assets/7572896c-0e1e-4af5-8255-ce7c73f32597" />

5. Configure the Windows NTP Client : Group policy Management Editor > Computer config > policies > administatrive > windows time service > time provider

<img width="592" height="543" alt="image" src="https://github.com/user-attachments/assets/bf60c4fd-b0ec-41f7-8e5d-f0d16715b37c" />

6. Create a new GPO, but this time it's to Allow RDP for Students : 
Group policy management editor > computer config > policies > administrative > windows component > remote desktop services > remote desktop session host > connections

<img width="530" height="345" alt="image" src="https://github.com/user-attachments/assets/c3a891ba-4e6f-45e9-8f30-bf25f4f0c672" />

And in this section you can Enabled/Disabled to allow users to connect remotely by using Remote Desktop Services and see different names in the list : 

<img width="591" height="554" alt="image" src="https://github.com/user-attachments/assets/b2f18d2f-80ed-49ec-b2e5-e3caa21c2392" />

<img width="456" height="225" alt="image" src="https://github.com/user-attachments/assets/df8c7deb-959e-4edf-b5ef-5616c6a817b1" />

7. For finish, you can see if your policy is activate or not : 

<img width="582" height="224" alt="image" src="https://github.com/user-attachments/assets/ecb776e2-f138-456c-8bb1-0f75f1243441" />

### 4. Questions : 

* **What does the acronym "fsmo" stand for in this course ? :** 

* **What is a GPO ? What is it for ? :** A GPO (Group Policy Object), is a virtual collection of policy settings. It is used by administrators to centrally manage and configure settings for users and computers.

* **In User Groups, what is the difference between a Security Group and a Distribution
Group? What are the possible scopes of a Security Group and what does each
scope mean? :**  



















