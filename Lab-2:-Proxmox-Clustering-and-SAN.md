# Proxmox Clustering and SAN

**Author** : Nathan Colson, Simon Dierickx and Arnaud Vandermeulen

**Date** : 01/11/2025


***

## Introduction

In this lab, we will continue from our initial setup to build a high-availability Proxmox cluster. This involves connecting our two Proxmox servers so they function as a single entity and configuring shared storage to allow for advanced features like live migration.


## Infrastructure Overview

The diagram below illustrates the target network infrastructure you will build. 
<img width="1056" height="735" alt="image" src="https://github.com/user-attachments/assets/bc83fcdf-c195-4992-ae86-d91a1a8556b2" />

### Legend

- **Internet**: Represents the external public network.
- **fwnu0001**: The primary edge firewall connecting the lab environment to the Internet.
- **Hyps-05**: The label for the overall physical host or cluster environment containing the hypervisors.
- **fwns2201**: The group's dedicated firewall/router. It manages routing between subnets and provides DHCP services.
- **stuMGM**: The management server, providing access to the hypervisors. It has a public-facing IP (`193.190.56.82:33891`) and an internal IP on the `172.31.80.0/24` network.
- **hyps2201** / **hyps2202**: The two dedicated hypervisors (hosts) where the virtual machines are deployed.
- **VM 1** / **VM 2**: Virtual Machines running on the `hyps2201` hypervisor.
- **ens19, ens20, ens21**: Physical network interfaces (NICs) on the hypervisors `hyps2201` and `hyps2202`.

### Network Zones

- **stuWan**: (Grey line) The "WAN" network (`172.31.90.0/24`) connecting the group firewall `fwns2201` (at interface `.11`) to the edge firewall `fwnu0001`.
- **Management Network**: (Black lines) Connects `stuMGM` (at `.22`) and `fwns2201` (at `.222` & `.122`) to the management interfaces of the hypervisors.
- **stuVmNet**: (Red & Blue lines) The network for Virtual Machines, identified by **VLAN 220** (`10.20.0.0/24`). It connects to the `ens19` interface on each hypervisor.
- **DHCP**: (Red lines) The `fwns2201` firewall (using its `.254` interface) acts as a DHCP server for the `stuVmNet`, providing IPs from the pool **.50 to .100** to the VMs.
- **stuMig**: (Green line) The dedicated Migration network (`10.250.1.0/24`). It connects the `ens20` interfaces of the hypervisors (IPs `.22` and `.122`) to handle VM migration traffic.
- **stuSAN**: (Purple line) The dedicated Storage Area Network (`10.250.0.0/24`). It connects the `ens21` interfaces of the hypervisors (IPs `.22` and `.122`) for shared storage access.

### The following diagrams illustrate the network architecture before and after the configuration of in Lab 2.

**Before (lab 1) :**

<img width="821" height="699" alt="image" src="https://github.com/user-attachments/assets/851ef086-3712-442a-b8d7-fa2e5e5881c4" />

**Before :**

<img width="1240" height="754" alt="image" src="https://github.com/user-attachments/assets/1bd28d6b-25ce-41ad-9487-5c31344bd903" />

**After :** 

<img width="1056" height="735" alt="image" src="https://github.com/user-attachments/assets/eaaf9ea0-6b0d-436a-94f9-b9653dac2385" />


## Core Concepts

### What is a Proxmox Cluster?

A cluster is a group of multiple Proxmox hypervisors that are connected and managed as a single system. Unlike other solutions like VMware, Proxmox does not require a separate, dedicated management tool. The key benefits of creating a cluster include:

* **Load Balancing**: Virtual machines (VMs) can be distributed across different hypervisors to optimize the use of system resources (CPU, RAM).

* **High Availability**: If one hypervisor (node) fails, its VMs can be automatically migrated and restarted on another hypervisor in the cluster.

* **Scalability**: It is easy to add or remove hypervisors from the cluster as your needs change.

* **Centralized Management**: The entire cluster, including all nodes and VMs, can be managed from a single web interface.

### The Importance of Shared Storage

A hypervisor needs a place to store two main things: the VM's configuration files and its virtual disks.

In a standalone setup, this storage is local (DAS). However, in a cluster, the storage must be shared so that all hypervisors can access it simultaneously. This is the critical component that allows a VM to run on any hypervisor in the cluster without needing to copy its large virtual disk files, enabling features like live migration.

### Storage Terminology

**NAS (Network-Attached Storage)** : provides high-level (file-based) storage over the network. It functions like a network share, using protocols like NFS or CIFS (Samba).

**SAN (Storage Area Network)** : is a specialized, high-speed network dedicated to connecting servers to storage resources. Unlike a NAS, a SAN provides low-level (block-based) access, making the storage appear to the hypervisors as if it were a locally attached disk.

* **iSCSI:** This is a SAN protocol that runs over standard TCP/IP networks. It is easier to deploy in smaller networks (like ours) compared to Fibre Channel.

* **LUN (Logical Unit Number)**: In a SAN, physical disks are typically grouped into RAID arrays on a dedicated storage machine. This storage space is then presented to the network as one or more LUNs, which the hypervisors can connect to.

### Proxmox Storage Management

Proxmox offers several technologies to manage the storage space provided by disks:

* **ZFS**: A powerful, modern file system combined with a logical volume manager. It includes built-in RAID, error correction, snapshots, and data compression.

* **LVM (Logical Volume Manager)**: A standard Linux tool that provides a flexible way to manage partitions (logical volumes). It is known for being lighter and simpler than ZFS but offers fewer advanced features (it natively supports snapshots but not built-in RAID or compression).

## Prerequisites

Before building the cluster, we must prepare our environment by adding a second hypervisor and a second test VM. We also need to update our Proxmox repositories.

### Architectural Overview

It is important to clarify our lab's topology. Our entire environment runs on the school's parent hypervisor, `hyp-05`.

Our components are all individual VMs running on `hyp-05`:

* **fwns2201**: Our pfSense firewall VM.

* **hyps2201**: Our first Proxmox hypervisor (Node 1).

* **hyps2202**: Our second Proxmox hypervisor (Node 2).

### 1. Second Proxmox Hypervisor (hyps2202)

We begin by installing our second hypervisor, `hyps2202`.

1. The installation process is identical to the one for hyps2201 as detailed in our [Lab 1: Installation and discovery of the Proxmox hypervisor](https://github.com/Mister-DS/Admin-reseaux/wiki/Lab-1:-Installation-and-discovery-of-the-Proxmox-hypervisor) documentation.

2. Network Configuration: The only difference is the unique IP address. We add 100 to the last octet of the first node's IP .

* **hyps2201** (Node 1) IP: `172.31.80.22/24`

* **hyps2202** (Node 2) IP: `172.31.80.122/24`

* **Gateway & DNS**: `172.31.80.254` (unchanged)

* **FQDN**: `hyps2202.lab.ephec-ti.be`

<img width="1733" height="799" alt="image" src="https://github.com/user-attachments/assets/8521e15e-eba2-4d4d-bff6-d19633c0a465" />


### 2. Second Virtual Machine

To validate cluster migration later, we need a second VM .

1. We log into our first hypervisor, hyps2201, and create a new Debian VM.

2. The creation process is identical to the one detailed in our [Installation and discovery of the Proxmox hypervisor](https://github.com/Mister-DS/Admin-reseaux/wiki/Installation-and-discovery-of-the-Proxmox-hypervisor).

<img width="1733" height="799" alt="image" src="https://github.com/user-attachments/assets/17e1db91-c890-4d91-9a29-d34d45a84dc4" />


3. We complete the Debian installation. This VM will get an IP from our pfSense DHCP server.

### 3. Proxmox Repositories

By default, Proxmox uses paid enterprise repositories. To receive security updates without a subscription, we must switch to the "no-subscription" repositories .

We perform this change on both hyps2201 and hyps2202 by following the [official Proxmox documentation](https://pve.proxmox.com/wiki/Package_Repositories).

## Network Preparation

Before we can create the cluster, we must configure the networks on both hypervisors (`hyps2201` and `hyps2202`) to handle dedicated traffic for storage (SAN) and migration.

### 1. Interface Mapping

First, we need to identify which physical interface on our Proxmox VMs corresponds to which network.

1. We log into our new parent hypervisor, `hyp-05`, using our credentials.

2. For both `hyps2201` and `hyps2202`, we go to the Hardware tab to find the `MAC` address for each network device and see which stuXXX bridge it's connected to.

3. We then log into the Shell of hyps2201 and hyps2202 and use `ip a` to match those MAC addresses to their Linux names (e.g., ens18, ens19, etc.).

<img width="844" height="546" alt="image" src="https://github.com/user-attachments/assets/530c378d-d3ec-4440-882a-4c030a65fe52" />

<img width="1138" height="458" alt="image" src="https://github.com/user-attachments/assets/0f095e6a-9960-4469-883f-5d17d63d0daf" />



### 2. Bridge Configuration

From our jump server, we log into the GUIs of our two Proxmox nodes (`https://172.31.80.22:8006` and `https://172.31.80.122:8006`). We then create three new Linux bridges on each node.

#### **On `hyps2201` (Node 1) :**

1. Bridge san:

* **Name**: `san`

* IPv4/CIDR: `10.250.0.22/24`

* Bridge ports: `ens21` (our interface linked to stuSan)

* MTU: `9000`

2. Bridge migration:

* **Name**: `mig`

* **IPv4/CIDR**: `10.250.1.22/24`

* **Bridge ports**: `ens20` (our interface linked to stuMig)

3. Bridge vmnets:

* **Name**: `vmnets`

* **IPv4/CIDR**: (Leave blank)

* **Bridge ports**: `ens19` (our interface linked to stuVmNet)

* **VLAN aware**: CHECKED

<img width="1733" height="799" alt="image" src="https://github.com/user-attachments/assets/31a27d20-629c-4460-9b5f-40ca5fb4fa9f" />


#### **On `hyps2202` (Node 2)**

1. Bridge san:

* **Name**: `san`

* **IPv4/CIDR**: `10.250.0.122/24`

* **Bridge ports**: `ens21` (our interface linked to stuSan)

* **MTU**: `9000`

2. Bridge migration:

* **Name**: `mig`

* **IPv4/CIDR**: `10.250.1.122/24` 

* **Bridge ports**: `ens20` (our interface linked to stuMig)

3. Bridge vmNet:

* **Name**: `vmnets`

* **IPv4/CIDR**: (Leave blank)

* **Bridge ports**: `ens19` (our interface linked to stuVmNet)

* **VLAN aware**: CHECKED

Finally, we click Apply Configuration on both machines to activate the new network settings.

<img width="1733" height="799" alt="image" src="https://github.com/user-attachments/assets/f74907f4-aa96-403a-9b6e-cd1cc50f0e28" />

And you have this infrastructure : 
<img width="1054" height="760" alt="image" src="https://github.com/user-attachments/assets/3c849b6d-4fae-47e7-a067-f61cd7e5000a" />


## Cluster Creation

With the networks prepared on both nodes, we can now formally create the cluster. This process involves initializing the cluster on the first node and then joining that cluster from the second node.

### 1. Initialize Cluster on hyps2201 (Node 1)

We log into our first hypervisor, `hyps2201`, which already contains our test VMs.

1. Navigate to **Datacenter** > **Cluster**.

2. Click **Create Cluster**

3. **Name**: `cluster-22` (using our GID of 22).

4. **Cluster Network**: We select the **migration** bridge.

<img width="1646" height="341" alt="image" src="https://github.com/user-attachments/assets/8fb447c4-1da8-411a-a38d-a838904d29c0" />

**Warning ⚠️ The lab instructions state that a Proxmox cluster cannot be easily modified or deleted once created. An error in this step would require a complete re-installation of both hypervisors. We must double-check our settings before proceeding.**

### 2. Join Cluster from `hyps2202` (Node 2)

After creating the cluster, we must add our second node to it.

1. On hyps2201, navigate to **Datacenter > Cluster > Join Information**. This displays the connection details needed for the second node.

2. Log into our second hypervisor, `hyps2202`

3. Navigate to **Datacenter > Cluster > Join Cluster**.

4. We paste the **Join Information** from `hyps2201` into the form and enter the root password for `hyps2201` to authorize the join.

<img width="1714" height="734" alt="image" src="https://github.com/user-attachments/assets/7fd7f1e9-a781-4995-94a3-af6a565e459b" />

After a few moments, the `hyps2202` node will appear in the GUI of `hyps2201` (and vice-versa), and both nodes will be managed under the "Datacenter" tree.

<img width="1714" height="734" alt="image" src="https://github.com/user-attachments/assets/d83868d1-a749-4e37-908b-9315195a9e1d" />

### 3. Configure Cluster Migration Network

As a final step, we configure the cluster to use our dedicated `migration` network for migrating VMs.

1. From either node, select **Datacenter** at the top of the resource tree.

2. Go to the **Options panel**.

3. Find and edit the **Migration Settings**.

4. Set the Network to our **migration bridge** IP range: `10.250.1.0/24`.

<img width="1714" height="734" alt="image" src="https://github.com/user-attachments/assets/9078210c-44fb-4ab7-b537-d6f1861dee19" />

## SAN Configuration (Shared Storage)

With the cluster formed, we now connect it to the shared storage (SAN). This will allow both nodes to access the same VM disks, enabling live migration.

This is a two-step process: first, we connect to the raw storage (the iSCSI target), and second, we create a usable LVM storage layer on top of it.

### 1. Connect to iSCSI Target

From the **Datacenter** level, we add the iSCSI storage provided by the lab environment.

1. Navigate to **Datacenter > Storage > Add > iSCSI**.

2. We fill in the details in the dialog:

* **ID**: We give it a logical name, such as `san-iSCSI`.

* **Portal**: `10.250.0.205` (This is based on the instruction 10.250.0.2HYPID and the fact that our parent hypervisor is hyp-05 ).

* **Nodes**: Ensure this is set to All (No restrictions).

3. After entering the Portal IP, Proxmox scans for available LUNs (Logical Unit Numbers).

4. In the Target dropdown menu, we must select the LUN that corresponds to our group, Group 22.

5. Click Add.

<img width="1714" height="734" alt="image" src="https://github.com/user-attachments/assets/4f650f52-4cfc-48a3-a106-7f1f257f28bb" />

### 2. Create LVM Storage

The iSCSI target is now visible to the cluster as a block device, but it is not yet a Proxmox storage location. We must create an LVM storage entry to make it usable for VMs.

1. Navigate to **Datacenter > Storage > Add > LVM**.

2. We configure the **LVM storage**:

* **ID**: We give it a name, such as `LVM`.

* **Base storage**: We select the iSCSI storage ID we just created (`iSCSI-Storage`).

* **Volume Group**: We select the available volume that corresponds to our group number (e.g., group-22).

* **Shared**: We check this box. This is critical for enabling migration between cluster nodes.

* **Nodes**: Ensure this is set to `All (No restrictions)`

<img width="864" height="473" alt="image" src="https://github.com/user-attachments/assets/7cee0c2c-4762-4d98-b410-448d0f164431" />

3. Click Add.

## Validation: Live Migration

We now have a fully functional Proxmox cluster with shared storage. The final step is to validate its primary feature: live migration.

1. Pre-migration Check: We confirmed that our two Debian VMs (both on hyps2201) could ping each other.

2. Live Migration:

* We right-clicked on one of the two VMs and selected Migrate (here 101).

* In the migration dialog, we selected our second node, `hyps2202`, as the target.

* Critically, we chose our `LVM` as the destination storage space, ensuring the disk itself would not be moved (as it's already on shared storage).

* While the live migration was in progress, we ran a continuous ping (ping -t) from the first VM to the VM being migrated. We observed minimal **packet loss** (only one or two dropped pings) during the entire process.

<img width="622" height="818" alt="image" src="https://github.com/user-attachments/assets/d2020879-7a67-4a7a-be23-010496a65ec3" />

3. Post-migration Check: After the migration completed, the VM was successfully running on `hyps2202`. We verified that both machines could still **ping** each other without any issues.


***

Sources :  File [Labo2-clustering.pdf](https://moodle.ephec.be/pluginfile.php/955840/mod_resource/content/0/Labo2-clustering.pdf)

_Note: Gemini was used to assist with spelling and syntax review for this documentation._