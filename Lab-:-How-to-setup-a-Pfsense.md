# How to set up a Pfsense Firewall

**Author** : Nathan Colson, Arnaud Vandermeulen and Simon Dierickx

**Date** : 14/11/2025

This guide walks you through the complete installation and configuration of a pfSense firewall, from the initial interface setup to deploying a VLAN for virtual machines with DHCP.

---

## 1. Prerequisites

Before you begin, ensure you have the following:
* Access to your hypervisor (e.g., Proxmox).
* A virtual machine (VM) ready for the pfSense installation (e.g., `fwns2201`).
* A clear IP addressing plan for your different networks (WAN, LAN/Management, VM Network).


***


## 2. Installation and Interface Identification

1.  **Start the VM**: Boot the pfSense VM and open the console to begin the standard installation.
2.  **Identify Interfaces**: Before configuring pfSense, you *must* know which virtual interface corresponds to which network.
    * From your hypervisor (Proxmox), go to the **Hardware** tab of your pfSense VM (e.g., `fwns2201`).
    * Note the MAC address for each interface (net0, net1, net2) and the bridge it's connected to (stuWan, stuMgm, stuVmNet).

<img width="723" height="360" alt="image" src="https://github.com/user-attachments/assets/de08f460-74e5-4c4e-83fd-e1ead5a7ddc5" />


***


## 3. Base Configuration (CLI)

After installation, pfSense reboots and presents you with a console (CLI) for initial setup.

1.  **Assign Interfaces**:
    * pfSense will ask you to assign your interfaces (e.g., `vtnet0`, `vtnet1`...). Use the MAC addresses you noted in step 2 to match them correctly.
    * **WAN**: Assign the interface connected to your external network (`stuWan`).
    * **LAN**: Assign the interface connected to your management network (`stuMgm`).
    * **OPT1**: Assign the interface for your VM network (`stuVmNet`).

2.  **Set IP Addresses**:
    * From the CLI menu, choose option **2) Set interface(s) IP address**.
    * **Configure WAN (Interface 1)**:
        * `Configure IPv4 address via DHCP?`: **n**
        * `New WAN IPv4 address`: **172.31.90.22/24** (Adjust to your addressing plan)
        * `Upstream gateway address`: **172.31.90.254** (Adjust to your addressing plan)
        * `Enable the DHCP server on WAN?`: **n**
    * **Configure LAN (Interface 2)**:
        * `New LAN IPv4 address`: **172.31.80.222/24** (Adjust to your addressing plan)
        * `Upstream gateway address`: <ENTER> (for none)
        * `Enable the DHCP server on LAN?`: **n**

> **Warning**
> Do not enable the DHCP server on *any* interface during this initial setup.

Here is the final result in the console once the interfaces are assigned and the IPs are configured:

<img width="1085" height="635" alt="image" src="https://github.com/user-attachments/assets/91ed580f-6350-4b48-b18e-606ad8665dbb" />


***


## 4. First Access to the Web Interface (GUI)

1.  **Login**: From a machine on the same management network (LAN/MGM), open a browser and enter the IP address you just configured for the LAN:
    `http://172.31.80.222`
2.  **Credentials**: Log in with the default credentials:
    * Username: `admin`
    * Password: `pfsense`
3.  **Change Password**: Follow the initial setup wizard to immediately change the `admin` password for security.

<img width="1086" height="655" alt="unnamed" src="https://github.com/user-attachments/assets/15eff1e2-8f5a-4a5a-a223-6660540748e0" />

4.  **Rename Interfaces**: For clarity, rename your interfaces.
    * Go to **Interfaces > Assignments**.
    * Rename `LAN` to `MGM` (or "Management").
    * Rename `OPT1` to `VMNet` (or "VM_Network").
    * Save.

<img width="1163" height="478" alt="unnamed" src="https://github.com/user-attachments/assets/f30c0181-0f46-4bf4-9ba5-9bc9b4d5ab2f" />

> **Note:** For this guide, you only need to focus on `WAN`, `MGM` (which you just renamed from `LAN`), and `OPT1`. The other interfaces (`VlanServer`, `VlanClient`) shown in this image are for different labs and can be ignored.


***


## 5. Create a VM Network (VLAN)

We will create a "tagged" virtual network to isolate our VM traffic.

1.  Go to **Interfaces > Assignments > VLANs**.
2.  Click the **Add** button on the right to create a new VLAN.

<img width="1171" height="319" alt="unnamed" src="https://github.com/user-attachments/assets/da8bc3ac-f289-45b3-8d08-6a1eaaa5e1a4" />

> **Note:** This image shows VLANs that have already been created for other labs. Your list will be empty at this stage.

3.  On the **VLAN Configuration** screen, fill in the fields:
    * **Parent Interface**: Select your VM network interface (e.g., `VMNet` or `vtnet2`).
    * **VLAN Tag**: `220` (or your chosen number).
    * **Description**: `VM_Network` (or a descriptive name).
4.  Click **Save**.

<img width="1169" height="412" alt="unnamed" src="https://github.com/user-attachments/assets/a8024948-5fd3-447e-a521-1f518b0f8c10" />


***


## 6. Configure the VLAN Interface

Now that the VLAN is created, we must assign it to an interface so we can enable it and give it an IP address.

1.  **Assign the Interface**:
    * Return to the **Interfaces > Assignments** tab.
    * At the bottom, in the "Available network ports" section, you should see your new VLAN (e.g., "VLAN 220 on vmnet...").
    * Click the **+ Add** button next to it to assign it. It will appear in the main list with a new name (e.g., `OPT2`).
    * Click **Save**.

<img width="1186" height="609" alt="unnamed" src="https://github.com/user-attachments/assets/7f283b58-1569-48ac-b2e3-e2a9d41b4514" />

> **Note:** In this image, the interface has already been assigned and named `VlanServer`. When you first add it, it will likely be named `OPT2` or `OPT3`. You can click on its name to edit it.

2.  **Configure the Interface**:
    * Click on the name of the new interface (e.g., `OPT2` or `VlanServer`) to open its configuration page.
    * Check the **Enable** box (Enable interface).
    * **IPv4 Configuration Type**: `Static IPv4`.
    * **IPv4 Address**: Enter the IP address that will be the gateway for your VMs (e.g., `10.22.0.254`) and select the subnet mask (`/24`).
    * Click **Save**.

<img width="1156" height="777" alt="unnamed" src="https://github.com/user-attachments/assets/94fd27e0-7fab-4690-9eb7-c6820beea16d" />

3.  **Apply Changes**: An **Apply Changes** button will appear at the top of the page. Click it to activate the new interface.


***


## 7. Firewall Configuration

By default, pfSense blocks all traffic on new interfaces. We must create a rule to allow traffic from our VMs.

1.  Go to **Firewall > Rules**.
2.  You will see tabs for all your interfaces (WAN, MGM, etc.). Click the tab for your new VLAN interface (e.g., **VLANSERVER** but you **OPT2**).

<img width="1189" height="295" alt="Sans titre" src="https://github.com/user-attachments/assets/f11f5c77-15c2-45e0-9361-daf8e4ad6c44" />

3.  Click the **+ Add** button (the one with an upward-facing arrow) to add a new rule.
4.  On the **Edit Firewall Rule** page, configure the following:
    * **Action**: `Pass`
    * **Interface**: `VLANSERVER` (or your interface name)
    * **Protocol**: `Any` (to allow all)
    * **Source**: `Any`
    * **Destination**: `Any`
    * **Description**: `Allow all traffic from VMNet`

<img width="1153" height="778" alt="Sans titre" src="https://github.com/user-attachments/assets/94b1c50d-21e3-4d32-8a1a-cc13d729fd3e" />

> **Note:** In the image above, the protocol might show `TCP` by default. Be sure to change it to `Any` to allow all types of traffic, as shown in the final result.

5.  Click **Save** at the bottom of the page.
6.  The new rule will now appear in the list for your `VLANSERVER` interface.

<img width="1195" height="354" alt="Sans titre" src="https://github.com/user-attachments/assets/01aaaab2-ab59-4b77-8c47-2b5430a48ef7" />

7.  An **Apply Changes** button will appear. Click it to activate the new rule.


***


## 8. DHCP Server Configuration

Finally, let's configure pfSense to automatically distribute IP addresses to your VMs on this new VLAN.

1.  Go to **Services > DHCP Server**.
2.  Click the tab for your new VLAN interface (e.g., **VLANSERVER**, but you **OPT2**).

<img width="1172" height="204" alt="Sans titre" src="https://github.com/user-attachments/assets/10c580c0-b975-4087-952b-5325b685c653" />

3.  On the configuration page for your interface:
    * Check the box **Enable DHCP server on VLANSERVER interface**.
    * Scroll down to the **Primary Address Pool** section.
    * Define the **Address Pool Range** for your VMs:
        * Example: `10.22.0.50` (From) to `10.22.0.100` (To).
4.  Click **Save** at the bottom of the page.

<img width="1193" height="821" alt="Sans titre" src="https://github.com/user-attachments/assets/b87a8a38-175d-455a-ad2e-c803b3dd2510" />

Your pfSense firewall is now configured, secured, and ready to serve your virtual machine network!


***

_Note: Gemini was used to assist with spelling and syntax review for this documentation._