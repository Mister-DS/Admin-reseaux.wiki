# How to set up a debian VM on Proxmox

**Author** : Nathan Colson, Arnaud Vandermeulen and Simon Dierickx

**Date** : 14/11/2025

This guide explains how to download a Debian ISO image and use it to create a new virtual machine (VM) on your Proxmox hypervisor.

---

## 1. Prerequisites

Before you begin, you must have a functional Proxmox hypervisor. Ensure you have the following:

* **Web interface access** to your Proxmox hypervisor (e.g., `https://172.31.80.22:8006`).
* **A ready VLAN network**: The network that will host your VM must be configured (e.g., on your pfSense firewall). Your Proxmox hypervisor must have a "VLAN aware" bridge (e.g., `vmnets`) ready to use.
* **A storage pool**: A storage space (e.g., `local` or `ZFS`) must be available to store the ISO image and the VM's future disk.

***

## 2. Download the Debian ISO Image

To create a VM, we first need the installation file (the ISO image). We will download it directly into Proxmox.

1.  In your hypervisor's interface (e.g., `hyps2201`), select your storage space from the left-hand menu. The `local` storage is perfect for ISOs.
2.  Click on the **ISO Images** tab.
3.  Click the **Download from URL** button.
4.  In the window that opens:
    * **URL**: Paste the link to the Debian Netinstall image. (e.g., `https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-13.1.0-amd64-netinst.iso`)
    * Click **Query URL**, then **Download**.

<img width="821" height="532" alt="image" src="https://github.com/user-attachments/assets/a52e792f-588c-4237-9b15-373a54e9ae2c" />

5.  Wait for the download to complete. The ISO image will now be available to create VMs.

***

## 3. Virtual Machine Creation (Wizard)

Now that the ISO is ready, we can create the VM.

1.  Click the blue **Create VM** button in the top right of your Proxmox interface.
2.  Follow the creation wizard. Pay close attention to the following tabs:

* **OS Tab**:
    * Select the "Use CD/DVD disc image file (iso)" option.
    * **Storage**: `local` (or wherever you downloaded the ISO).
    * **ISO Image**: Select the Debian image you just downloaded (e.g., `debian-13.1.0-amd...`).

    <img width="765" height="583" alt="image" src="https://github.com/user-attachments/assets/50cef9e8-29fa-47bb-8da9-c5bc6152bcaf" />

* **Disks Tab**:
    * **Bus/Device**: `VirtIO Block` (for better performance).
    * **Storage**: `ZFS` (or your preferred storage for the VM).
    * **Size (GiB)**: `8` (or the desired size).

    <img width="765" height="583" alt="image" src="https://github.com/user-attachments/assets/a5613621-254f-4bad-89a6-203fd50789d5" />

* **Network Tab**: This is the most important step for connectivity.
    * **Bridge**: `vmnets` (the "VLAN aware" bridge you created).
    * **VLAN Tag**: `220` (or the VLAN ID for your VM network).
    * **Uncheck** the `Firewall` box.

3.  Confirm and finish the creation. The VM will appear in the left-hand menu.


***


## 4. Debian Installation

Once the VM is created, it will appear in the left-hand menu. It's time to install it.

1.  Select your new VM (e.g., `100 (uvm 100)`).
2.  Click **Start** in the top right.
3.  Immediately go to the **Console** tab.
4.  Follow the steps of the Debian installer. A standard graphical or netinstall is sufficient.
5.  Once the installation is complete, the VM will reboot and present you with the login screen.

<img width="1023" height="513" alt="image" src="https://github.com/user-attachments/assets/0d76ba1c-6d79-4b02-be8a-c12aba11c816" />


***


## 5. Final Verification

Once the VM is installed and rebooted, log in to the console with the user and password you created during the Debian installation.

1.  **Check the IP address**:
    * Type the command `ip a`
    * Verify that your interface (e.g., `ens18`) has received an IP address from your DHCP server (pfSense) within the range you defined (e.g., `10.22.0.50`).
2.  **Check Internet access**:
    * Type the command `ping 1.1.1.1`
    * You should receive replies, confirming your VM has internet access through your firewall.

<img width="575" height="213" alt="image" src="https://github.com/user-attachments/assets/b20e4a05-22a5-44ed-80fc-c939f0a89ea6" />


***

_Note: Gemini was used to assist with spelling and syntax review for this documentation._