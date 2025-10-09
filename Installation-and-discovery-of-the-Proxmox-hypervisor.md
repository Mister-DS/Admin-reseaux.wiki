# This page has for goal to explain, how we install and discover Proxmox hypervisor

# Pfsense : 

For the first, we need to go on the hypervisor and setup this : 

1) We need to install 'Pfsense' 
2) After the reboot, we need to : 
- Assign the interface attached to stuWan -> Wan 
- Assign the interface attached to stuMgm -> Lan
- Assign the last interface -> OPT1

(photo) 

3) We need to assign the IP address to WAN interface and not enable DHCP : `here : 172.31.90.22 255.255.255.0`

(photo) 

4) After, we need to give an ip address to LAN interface : `here : 172.31.80.22 255.255.255.0`

(photo)

5) After that, we can have access to the GUI from the jump server, for that we need to install an application to have access to a remote pc like 'Remmina' on linux : 

(photo)

After you are connected to Pfsense and you need to configure VLAN interface on our proxmox to reach internet : 

In the interface > Assignments > Vlans and create a VLAN with GID and that gives ==> 220 as VLAN tag 

<img width="1670" height="376" alt="image" src="https://github.com/user-attachments/assets/6586c81f-8d80-4b9f-8ac5-c6129c2dd7c8" />

After, go back to Interfaces > Assignments and add a new interface : 

<img width="1630" height="689" alt="image" src="https://github.com/user-attachments/assets/1abeae62-c3b1-46eb-b9dc-3e936c80e672" />

Here, we allow : 
- WAN
- LAN
- VMNets 
- And OPT2
For configure OPT2, enable it and give an ip in the 10.GID.0.0/24 (`here : 10.22.0.254/24`)

<img width="1888" height="998" alt="image" src="https://github.com/user-attachments/assets/2903dbb2-2cd0-4bea-8d69-84d2ce9066a6" />

### !! Don't forget to save and apply the changes !!

Now we need to create rules on the new interface. For that, go on Firewall > Rules 

<img width="1414" height="513" alt="image" src="https://github.com/user-attachments/assets/4532517e-1efd-4157-86b6-36f00231e53e" />


### !! Don't forget to save and apply the changes !!

If you have a good configuration, you can : 
- Reach your management IP from the jump server 
- You have access to the internet on your Proxmox 
- The vlan configuration will be validated later

After we enable DHCP on OPT2. Go on Services > DHCP Server, select OPT2 and enable the DHCP : 

<img width="1486" height="958" alt="image" src="https://github.com/user-attachments/assets/105c4589-ea1c-49e0-ac0e-e2492dc99385" />

## Your firewall is ready ! 

# Network In proxmox : 

Proxmox is a hypervisor, and he's responsible for the interconnecting the virtual machines with each other and external network. For this, we used Linux Bridge. 

Linux Bridge is a virtual switch, and when you connect the interface of a VM to this, it's like plugging a cable into a switch.

This is the bridge configuration (*1): 

1. Interconnect the operating system of the hypervisor to the virtual switch. This is done
automatically when you assign an IP address
2. Enable VLAN recognition on your switch so that you have multiple layer two zones on the
same switch
3. Interconnect one of the physical interfaces with the switch to extend layer one connectivity
beyond the hypervisor.

After that, we need to install ProxMox, the VM is called : `hyp2201`. Choose the installation GUI. Be careful we need to choose 8GB disk !

We need to setup three things : 
1. hostname is : hypsGID01.lab.ephec-ti.be, `here : hyps2201.lab.ephec-ti.be`,
2. ip Address is : 172.31.80.GID/24, `here : 172.31.80.22/24`,
3. Gateway 172.31.80.254,
4. DNS Server : 172.31.80.254

<img width="1135" height="714" alt="image" src="https://github.com/user-attachments/assets/f57c78aa-81c5-48ae-b8c9-183be8210784" />

After the installation of Proxmox, we need to remotely connect to the jump machine.
With a remote access, log in to the GUI Proxmox with address : `172.31.80.22:8006` (8006 is the default port of the proxmox GUI).

## Configuration : 

We select our hypervisor, and we go on Network tab to create a Linux Bridge also called : _vmnets_

<img width="790" height="466" alt="image" src="https://github.com/user-attachments/assets/d3e09a92-ed13-4257-9776-eda08c629119" />

- Not give IP address
- Enable Vlan on it
- Link it with the phusical interface 

### !! Don't forget to apply the changes !!


After, go to the Disk tab > ZFS and create a ZFS volume is RAID 1 with 2 available disks.

<img width="821" height="532" alt="image" src="https://github.com/user-attachments/assets/6f12e30c-6cf7-4283-9ca4-d359203dde75" />

We need to download a linux image and install on our VM. For that, select local storage under our hypervisor and go to iso images : 

<img width="1558" height="286" alt="image" src="https://github.com/user-attachments/assets/01ca5cce-6f47-46c5-84cd-1d3994e16b5b" />

<img width="821" height="532" alt="image" src="https://github.com/user-attachments/assets/2c75987a-c859-4c1a-9a1a-da093e90129b" />

This Operation is to create a virtual machine on Proxmox.

## Validation : 

We need to check our Vlan configuration, for that, go to proxmox GUI and create a vlan network interface. 
1. Give it a name like `vmnets.220`, and if the name is correctly entering, the vm set automatically the correct parent interface and the vlan tag 
2. Give an IP like 10.GID.0.253/24, `here : 10.22.0.253/24`

<img width="901" height="456" alt="image" src="https://github.com/user-attachments/assets/c843041b-b848-4f86-9d4a-58306295d33d" />

Now, if it's correct, you can ping `10.22.0.254` : 

<img width="701" height="287" alt="image" src="https://github.com/user-attachments/assets/29efa5fb-e790-42e7-bcc0-a7bd4f606646" />

##  Virtual Machine : 

Now we need to create a VM, we use the default parameter except for : 
- OS : put our ISO image
- Disk : set size to 8Go and choose VirtIO Bloc
- Network : disable the firewall and add same vlan tag 

<img width="765" height="583" alt="image" src="https://github.com/user-attachments/assets/ea0446e4-0581-4731-8a2b-e35f1ff569e0" />

<img width="765" height="583" alt="image" src="https://github.com/user-attachments/assets/3d537605-ede0-4aa0-bf88-dd9dc27d34d3" />

And now we can install and use our VM : 

<img width="1871" height="938" alt="image" src="https://github.com/user-attachments/assets/22e3da66-5fd7-45f6-8eeb-b04603167c9c" />




Sources : 
*1 : File Labo1-discovery.pdf