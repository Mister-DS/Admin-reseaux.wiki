# Proxmox Hypervisor Installation and Discovery Lab

**Author** : Nathan Colson, Simon Dierickx and Arnaud Vandermeulen

**Date** : 01/11/2025

This documentation guides you through the setup and configuration of a virtualized network environment using Proxmox VE, as part of the Network Administration lab course.


***


## Infrastructure Overview

The diagram below illustrates the target network infrastructure you will build.
<img width="719" height="527" alt="Capture d’écran du 2025-10-22 15-29-28" src="https://github.com/user-attachments/assets/c19d3adc-ffcf-4364-8e08-83608b1911bd" />

Here the diagram show

### Legend

- **Internet**: Represents the external public network.

- **fwnu0001**: The primary edge firewall connecting the lab environment to the Internet.

- **hyp-01**: The main physical host or cluster housing the student environments.

- **fwns0501** : Your group's dedicated firewall/router (a pfSense VM) that segregates your subnets. The 05 corresponds to the demo group ID.

- **jmps0001** : The jump server providing access to the management network.

- **hyps0501** / **hyps0502** : Your two dedicated Proxmox hypervisors where you will deploy virtual machines.

- **VM**: Virtual Machines running on your hypervisors.

- **SAN** (Storage Icon) : Storage Area Network that will be interconnected with your hypervisors.

### Network Zones

- **stuWan**: The "WAN" network for your group's firewall, connecting fwns0501 to the edge firewall fwnu0001.

- **stuMgm** : The Management subnet, used to access and manage your firewall (fwns0501) and your Proxmox hypervisors (hyps0501, hyps0502) via the jump server.

- **stuVmNet**: The network dedicated to your Virtual Machines. It connects your firewall to the hypervisors, allowing VMs to communicate.

- **sutMig**: A dedicated network for Migration traffic between your two hypervisors.

- **stuSan** : The Storage network used to connect your hypervisors to the SAN.

### The following diagrams illustrate the network architecture before and after the configuration of in Lab 1.

**Before :** 

<img width="1025" height="682" alt="image" src="https://github.com/user-attachments/assets/c7b85308-c395-4204-8f9f-a56a99ecf566" />

**After :**

<img width="1023" height="662" alt="image" src="https://github.com/user-attachments/assets/2cd94304-e30c-4bf0-a8ac-af2107ee4ff5" />


## Accessing the Lab Environment (Group 22)

To begin, we must connect to the lab's jump server from an EPHEC machine. As we are Group 22, we use RDP (Remote Desktop Protocol) to connect to the address `193.190.65.82:33891`. We used Remmina on Linux for the connexion.

Our username is stu22. The initial default password was Test1234! , which we changed immediately upon our first login as instructed.

<img width="874" height="201" alt="image" src="https://github.com/user-attachments/assets/a16da4e8-c662-4fa2-ac41-839ee7276875" />


We can access the Proxmox host GUI by opening a web browser on our own pc and navigating to `https://hyp-01.lab.ephec-ti.be`. We log in with our same jump server credentials (stu22 and our new, updated password).

<img width="1920" height="646" alt="image" src="https://github.com/user-attachments/assets/e2755201-6caa-4d2e-9f9b-981866049530" />


## pfSense Firewall (fwns2201) Installation : 

### Initial Setup and WAN Configuration

Inside the `https://hyp-01.lab.ephec-ti.be` Proxmox interface, we locate our group's virtual machine, _fwns2201_ (as we are Group 22), and power it on.

1. Identify WAN Interface: We navigate to the Hardware tab of the fwns2201 VM to identify the MAC address of the network device attached to the stuWan bridge.

- net0 (stuWan) MAC Address: `BC:24:11:61:56:4F`.

<img width="1920" height="375" alt="image" src="https://github.com/user-attachments/assets/f12e5d13-2512-4c0a-b179-6cdb8fcfd757" />

2. Start Installation: We switch to the Console tab to begin the pfSense installation.

3. Configure WAN: When prompted by the installer, we select the interface matching our stuWan MAC address as the WAN interface. We configure it with the following static IP settings:

* IP Address: 172.31.90.22/24

* Default Gateway: 172.31.90.254

* DNS Server: 172.31.90.254

### Interface Assignment and IP Configuration

After the installation, the `fwns2201` VM reboots and presents the pfSense command-line (CLI) configurator.

1. **Interface Assignment**

We are first prompted to assign the network interfaces. We match them based on the MAC addresses we previously noted from the Proxmox hardware tab.

* **WAN**: We assign the interface connected to stuWan (e.g., vtnet0).

* **LAN**: We assign the interface connected to stuMgm (e.g., vtnet1).

* **OPT1**: We assign the remaining interface connected to stuVmNet (e.g., vtnet2).

2. IP Address Configuration : From the main CLI menu, we select option 2 ("Set interface(s) IP address") to configure our interfaces.

**WAN (Interface 1):**

* Configure IPv4 address via DHCP?: `n`

* New WAN IPv4 address: `172.31.90.22/24`

* Upstream gateway address: `172.31.90.254`.

* Configure IPv6 address via DHCP6?: `n`.

* Enable the DHCP server on WAN?: `n`.

* Revert to HTTP as the webConfigurator protocol?: `n`.


**LAN (Interface 2):**

* Configure IPv4 address LAN interface via DHCP?: `n`.

* New LAN IPv4 address: `172.31.80.222/24`

* Upstream gateway address: Press <ENTER> for none.

* Configure IPv6 address LAN interface via DHCP6?: `n`.

* Enable the DHCP server on LAN?: `n`.

* Revert to HTTP as the webConfigurator protocol?: `n`.

**Warning ⚠️ As per the instructions, we must not enable the DHCP server on any interface during this setup.**

### Initial Login

From our jump server (stu22), we can now access the pfSense webConfigurator

1. We open a web browser and navigate to the IP address we configured for the LAN interface: `http://172.31.80.222`
2. We log in using the default credentials: 

* Username: `admin`
* Password: `pfsense`

As per security best practices, we changed this default password immediately upon our first login.

<img width="1086" height="655" alt="Capture d’écran du 2025-10-22 16-17-52" src="https://github.com/user-attachments/assets/20be4cab-f7c3-458a-914a-21127f7dedbe" />


To align with the infrastructure diagram and avoid confusion, we rename the interfaces in the GUI. The interface labeled LAN is used for management, while OPT1 will handle traffic for our virtual machines.

We navigate to **Interfaces > Assignments** and change the names:

* Rename LAN -> MGM

* Rename OPT1 -> VMNet


## PFSENSE Configuration

We will now configure a VLAN interface on pfSense. This will create a new, tagged network segment for our virtual machines, allowing them to communicate through the firewall and reach the internet.
 
1. In the pfSense GUI, we navigate to Interfaces > Assignments > VLANs. 

2. We click Add to create a new VLAN with the following settings:

Parent Interface: `VMNet`.

VLAN Tag: `220`

Description: We add a description, such as `VM_Network`.

3. We Save the new VLAN configuration.

<img width="1670" height="376" alt="image" src="https://github.com/user-attachments/assets/6586c81f-8d80-4b9f-8ac5-c6129c2dd7c8" />

1. Assign Interface: We navigate back to the Interfaces > Assignments tab. We see our new VLAN (VLAN 220 on VMNet) listed as an available network port. We click Add to assign it as a new interface, which is named OPT2 by default.

<img width="1630" height="689" alt="image" src="https://github.com/user-attachments/assets/1abeae62-c3b1-46eb-b9dc-3e936c80e672" />

2. Configure Interface: We click on the new OPT2 interface to configure it.

* We check the Enable box to enable the interface.

* We set IPv4 Configuration Type to Static IPv4.

* We assign the IPv4 Address: 10.22.0.254 with a /24 subnet mask.

<img width="1888" height="998" alt="image" src="https://github.com/user-attachments/assets/2903dbb2-2cd0-4bea-8d69-84d2ce9066a6" />

3. Apply Changes: We Save the configuration and then click Apply Changes when prompted to make the new interface active.

### Firewall Rule

To allow traffic from our new VLAN, we must create a firewall rule.

1. Navigate to Firewall > Rules and select the OPT2 tab.

2. Click Add to create a new rule with the following settings:

* Action: `Pass`

* Interface: `OPT2`

* Protocol: `Any`

* Source: `Any`

* Destination: `Any`

* Description: `Allow all traffic from VMNet`

<img width="1414" height="513" alt="image" src="https://github.com/user-attachments/assets/4532517e-1efd-4157-86b6-36f00231e53e" />

3. Save the rule and click Apply Changes when prompted.


If you have a good configuration, you can : 
- Reach your management IP from the jump server 
- You have access to the internet on your Proxmox 
- The vlan configuration will be validated later

### DHCP Server Configuration

To automatically assign IP addresses to the virtual machines on our OPT2 network, we enable the DHCP server.

1. Navigate to `Services > DHCP Server` and select the **OPT2** tab.

2. Check the box to `Enable DHCP server` on **OPT2** interface.

3. Set the Subnet to `10.22.0.0` and the Subnet mask to `/24`.

4. Define an **Address Pool Range** for the **DHCP leases** (e.g., `10.22.0.50` to `10.22.0.100`).

<img width="1486" height="958" alt="image" src="https://github.com/user-attachments/assets/105c4589-ea1c-49e0-ac0e-e2492dc99385" />

5. Save the configuration and Apply Changes when prompted.

### Your firewall is now ready ! 

## Network In proxmox : 

Proxmox VE is a hypervisor, and one of its responsibilities is to interconnect virtual machines with each other and with the external network. In this lab, we will only use the Linux Bridge.

A Linux Bridge is essentially a virtual switch. When you connect a virtual machine's interface to a Linux bridge, it is like plugging a cable into a physical switch.

This is the bridge configuration (*1): 

1. Interconnect the hypervisor's OS: This connects the hypervisor's operating system to the virtual switch. This is done automatically when you assign an IP address to the bridge.

<img width="730" height="393" alt="image" src="https://github.com/user-attachments/assets/c4471b35-8419-4500-b789-94650c97a33a" />


2. Enable VLAN recognition: This allows the switch to support multiple layer two zones on the same switch by recognizing VLAN tags.

3. Interconnect physical interfaces: This links one of the hypervisor's physical interfaces with the switch to extend layer one connectivity beyond the hypervisor.

<img width="730" height="393" alt="image" src="https://github.com/user-attachments/assets/628d0954-284d-4044-b4b2-6629c8405d96" />


When adding a network adapter to a VM, you can attach it to any bridge and add a VLAN tag if relevant.


### Proxmox Hypervisor Installation (hyps2201)

With the firewall ready, we return to the `https://hyp-01.lab.ephec-ti.be` interface to install our first Proxmox hypervisor, `hyps2201`.


Installation Steps: 

1. From the main Proxmox host GUI (hyp-01), we power on our virtual machine hyp2201

<img width="905" height="465" alt="image" src="https://github.com/user-attachments/assets/18054065-792a-4576-a25e-f5b59c369ba3" />


2. We open the console and select the GUI installation option.

3. When prompted for the target disk, we select the 8GB disk.

4. In the network configuration screen, we must select the correct management interface. We verify the MAC address in the Hardware tab of the VM to ensure we select the network device connected to the stuMgm bridge.

5. We configure the management network using our Group ID (GID 22) as follows:

* IP Address: `172.31.80.22/24`

* Gateway: `172.31.80.254`

* DNS Server: `172.31.80.254`

* FQDN: `hyps2201.lab.ephec-ti.be`

<img width="1135" height="714" alt="image" src="https://github.com/user-attachments/assets/f57c78aa-81c5-48ae-b8c9-183be8210784" />

<img width="1920" height="568" alt="image" src="https://github.com/user-attachments/assets/6bc3cf90-a3d3-4818-b84f-3f5ae9703f1b" />


Once the installation is complete and **hyps2201** has rebooted, we can access its graphical user interface (GUI).

1. From our jump server (**stu22**) , we open a web browser.

2. We navigate to our hypervisor's management URL, using HTTPS and the default port 8006: `https://172.31.80.22:8006`

3. We accept the browser's security warning (due to the self-signed SSL certificate).

4. We log in using the `root` user and the **password** we set during the Proxmox installation.

<img width="914" height="364" alt="image" src="https://github.com/user-attachments/assets/0f4a82b1-2644-429f-9975-0821d49cf3dc" />


### Proxmox Hypervisor Configuration (hyps2201) : 

After logging into the hyps2201 GUI, we perform the initial setup for networking and storage.

**Network Configuration (Linux Bridge)**

1. We create a new Linux Bridge to handle all our VM traffic.

2. We click Create > Linux Bridge.

3. We configure the bridge as follows:

* Name: vmnets

* IP/CIDR: Left blank (no IP address).

* Bridge ports: We add the interface connected to the stuVmNet network : `ens19`

* VLAN aware: We check this box to enable VLAN recognition.


<img width="790" height="466" alt="image" src="https://github.com/user-attachments/assets/d3e09a92-ed13-4257-9776-eda08c629119" />


We click Create and then Apply Configuration to make the changes active.


**Storage Configuration (ZFS)**

We configure the two 16G disks into a single, resilient storage pool using ZFS.

1. We select the hypervisor and go to the Disks > ZFS tab.

2. We click Create: ZFS.

3. We configure the ZFS pool:

* Name: `ZFS`

* RAID Level: Mirror (RAID 1)

* Disks: We select the two available 16G disks (/dev/vdb and /dev/vdc).

<img width="761" height="434" alt="image" src="https://github.com/user-attachments/assets/35cff15e-fecd-479f-a111-55b9cf1d3e57" />

4. We click Create to set up the mirrored volume.

<img width="821" height="532" alt="image" src="https://github.com/user-attachments/assets/6f12e30c-6cf7-4283-9ca4-d359203dde75" />

Finally, we download the Debian 13 "netinstall" image, which is recommended due to its small size.

1. We select the local storage (or our newly created ZFS storage) for our node

2. We go to the ISO Images panel.

<img width="1558" height="286" alt="image" src="https://github.com/user-attachments/assets/01ca5cce-6f47-46c5-84cd-1d3994e16b5b" />

3. We click Download from URL and paste the following link: 
`https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-13.1.0-amd64-netinst.iso` 

<img width="821" height="532" alt="image" src="https://github.com/user-attachments/assets/2c75987a-c859-4c1a-9a1a-da093e90129b" />

4. We wait for the download to complete.

This Operation is to create a virtual machine on Proxmox. Then our hyps2201 hypervisor is now ready for virtual machine deployment.

### VLAN Configuration Validation : 

To confirm that our VLAN is correctly configured and that our hyps2201 hypervisor can communicate with our fwns2201 firewall over the tagged network, we will perform a quick validation.

1. From our hyps2201 Proxmox GUI, we select the hypervisor and go to the Network tab.
 
2. We click Create > Linux VLAN to add a new VLAN interface.

3. We configure the interface with the following settings:

* Name: `vmnets.220`

* IPv4/CIDR: `10.22.0.253/24`

<img width="901" height="456" alt="image" src="https://github.com/user-attachments/assets/c843041b-b848-4f86-9d4a-58306295d33d" />

4. We click Create, and then Apply Configuration to activate the new interface.

5. Finally, we open the Shell for our hyps2201 node.

6. We test connectivity by pinging our pfSense firewall's **OPT2** interface IP address `10.22.0.254`

`root@hyps2201:~# ping 10.22.0.254`

<img width="701" height="287" alt="image" src="https://github.com/user-attachments/assets/29efa5fb-e790-42e7-bcc0-a7bd4f606646" />

A successful ping confirms that our VLAN configuration is working correctly.

###  Virtual Machine Deployment (Debian) : 

We are now ready to deploy our first virtual machine (VM) on the hyps2201 hypervisor.

1. In the Proxmox GUI, we click Create VM. We accept the default parameters for most settings, with the following exceptions:

* OS: We select the Debian netinstall ISO we downloaded earlier (debian-13.1.0-amd64-netinst.iso)

* Disks: We set the Bus/Device to **VirtIO** Bloc and the Size to **8 GiB**.

* Network: We set the VLAN Tag to `220` (to match the VLAN configured on our pfSense firewall) and uncheck the Firewall option

<img width="765" height="583" alt="image" src="https://github.com/user-attachments/assets/ea0446e4-0581-4731-8a2b-e35f1ff569e0" />

After the VM is created, we power it on and proceed with a standard Debian installation

<img width="765" height="583" alt="image" src="https://github.com/user-attachments/assets/3d537605-ede0-4aa0-bf88-dd9dc27d34d3" />

And now we can install and use our VM : 

<img width="1871" height="938" alt="image" src="https://github.com/user-attachments/assets/22e3da66-5fd7-45f6-8eeb-b04603167c9c" />

Once installed, the VM should automatically get an IP address from our pfSense DHCP server (in the 10.22.0.0/24 range) and have full access to the internet.



***


Sources : 
*1 : File Labo1-discovery.pdf

_Note: Gemini was used to assist with spelling and syntax review for this documentation._