# How to set up a Pfsense Firewall

**Author** : Nathan Colson, Arnaud Vandermeulen and Simon Dierickx

**Date** : 14/11/2025

This guide walks you through the complete installation and configuration of a pfSense firewall, from the initial interface setup to deploying a VLAN for virtual machines with DHCP.

---

## 1. Requirements

 Make sure you have the following before you start:
 * Having access to your hypervisor (Proxmox, for example).
 * A virtual machine (VM), such as `fwns2201`, that is prepared for the pfSense installation.
 * A well-defined IP addressing strategy for each of your networks (WAN, LAN/Management, and VM Network).


***


## 2. Configuration and Interface Recognition

1. **Start the VM**: To start the standard installation, boot the pfSense VM and open the console.
2. **Identify Interfaces** You *must* be aware of which virtual interfaces are associated with which networks prior to configuring pfSense.
    * Navigate to the **Hardware** tab of your pfSense virtual machine (e.g., `fwns2201`) from your hypervisor (Proxmox).
    * Keep track of each interface's MAC address (net0, net1, net2) as well as the bridge to which it is connected (stuWan, stuMgm, stuVmNet).

<img width="723" height="360" alt="image" src="https://github.com/user-attachments/assets/de08f460-74e5-4c4e-83fd-e1ead5a7ddc5" />


***


## 3. Configuring the Base (CLI)

 Following installation, pfSense reboots and displays a console (CLI) for initial configuration.

1. pfSense will ask you to assign your interfaces (such as `vtnet0` and `vtnet1`).  Make sure they match by using the MAC addresses you wrote down in step 
     * **WAN**: Designate the interface (`stuWan`) that is linked to your external network.
     * **LAN**: Designate the interface that is linked to your management network (`stuMgm`).
     * **OPT1**: Set up your virtual machine network's interface (`stuVmNet`).

2. **Configure IP Addresses**: *  Select the option **2) Set interface(s) IP address** from the CLI menu. Set up WAN (Interface 1)**: *  `Set up an IPv4 address using DHCP?`: **n** *  **172.31.90.22/24** is the new WAN IPv4 address.  (Adapt to your addressing strategy.)
         *  The address of the upstream gateway is **172.31.90.254**.  (Adapt to your addressing strategy.)
         *  `Enable the DHCP server on WAN?`: **n** * ** Set up LAN (Interface 2)**: *  **172.31.80.222/24** is the new LAN IPv4 address.  (Adapt to your addressing strategy.)
         *  `Upstream gateway address`: <ENTER> (none)
         *  `Activate the DHCP server on the local area network? : **n**

> **Caution**   During this initial setup, do not enable the DHCP server on *any* interface.

 After the interfaces are assigned and the IPs are configured, the console displays the following final result:

<img width="1085" height="635" alt="image" src="https://github.com/user-attachments/assets/91ed580f-6350-4b48-b18e-606ad8665dbb" />


***


## 4.  Initial Web Interface (GUI) Access

 1.   **Login**: Open a browser on a computer connected to the same management network (LAN/MGM) and type in the IP address you just set up for the LAN:
 `http://172.31.80.222`
 2.   **Credentials**: Enter the standard login information:
 * Login name: `admin`
 * Password: `pfsense`
 3.   **Change Password**: To ensure security, change the `admin` password right away by following the initial setup wizard.

<img width="1086" height="655" alt="unnamed" src="https://github.com/user-attachments/assets/15eff1e2-8f5a-4a5a-a223-6660540748e0" />

4.  **Rename Interfaces**: For clarity, rename your interfaces.
    * Go to **Interfaces > Assignments**.
    * Rename `LAN` to `MGM` (or "Management").
    * Rename `OPT1` to `VMNet` (or "VM_Network").
    * Save.

<img width="1163" height="478" alt="unnamed" src="https://github.com/user-attachments/assets/f30c0181-0f46-4bf4-9ba5-9bc9b4d5ab2f" />

> **Note:** For this guide, you only need to focus on `WAN`, `MGM` (which you just renamed from `LAN`), and `OPT1`. The other interfaces (`VlanServer`, `VlanClient`) shown in this image are for different labs and can be ignored.


***


## 5. Establish a virtual machine network (VLAN)

 To separate our virtual machine traffic, we will establish a "tagged" virtual network.

 1. Select **Interfaces > Assignments > VLANs**.
 2. To create a new VLAN, click the **Add** button on the right.

 <img width="1171" height="319" alt="unnamed" src="https://github.com/user-attachments/assets/da8bc3ac-f289-45b3-8d08-6a1eaaa5e1a4" />

 > **Note:** This picture displays VLANs that have previously been set up for other labs.  At this point, your list will be empty.

 3. Complete the following fields on the **VLAN Configuration** screen:
     * **Parent Interface**:  Choose your virtual machine network interface, such as `VMNet` or `vtnet2`.
     * **VLAN Tag**: `220` (or your chosen number).
     * **Description**: `VM_Network` (or a name that describes it).
 4. Select **Save**.

<img width="1169" height="412" alt="unnamed" src="https://github.com/user-attachments/assets/a8024948-5fd3-447e-a521-1f518b0f8c10" />


***


## 6. Set up the VLAN interface

 After the VLAN has been created, it needs to be assigned to an interface in order to be enabled and assigned an IP address.

1.  **Assign the Interface**: * Go back to the tab labeled **Interfaces > Assignments**.
     *  Your new VLAN should appear at the bottom under "Available network ports" (e.g., "VLAN 220 on vmnet...").
     *  To assign it, click the **+ Add** button next to it.  It will have a new name (such as `OPT2`) when it appears in the main list.
     * Press **Save**.

 <img width="1186" height="609" alt="unnamed" src="https://github.com/user-attachments/assets/7f283b58-1569-48ac-b2e3-e2a9d41b4514" />

**Note:**   The name `VlanServer` has already been assigned to the interface in this image.   When you first add it, it will most likely be called `OPT2` or `OPT3`.   You can click on it to change its name.

 2. **Configure the Interface**: * To access the configuration page for the new interface, click on its name (for example, `OPT2` or `VlanServer`).
     *  To enable the interface, check the **Enable** box.
     * `Static IPv4` is the IPv4 configuration type.
     * **IPv4 Address**:  Choose the subnet mask (`/24`) and enter the IP address that will serve as your virtual machines' gateway (e.g., `10.22.0.254`).
     * Press **Save**.

 <img width="1156" height="777" alt="unnamed" src="https://github.com/user-attachments/assets/94fd27e0-7fab-4690-9eb7-c6820beea16d" />

 3. **Apply Changes**: At the top of the page, there will be a **Apply Changes** button.  To make the new interface active, click it.


***


## 7. Configuring a Firewall

 All traffic on new interfaces is blocked by default by pfSense.  To permit traffic from our virtual machines, we need to establish a rule.

 1. Select **Firewall > Rules**.
 2. All of your interfaces (WAN, MGM, etc.) will be displayed as tabs.  To access your new VLAN interface (for example, **VLANSERVER** but you **OPT2**), click the corresponding tab.

 <img width="1189" height="295"  alt="Sans titre" src="https://github.com/user-attachments/assets/f11f5c77-15c2-45e0-9361-daf8e4ad6c44" />

 3. To add a new rule, click the **+ Add** button (the one with the upward-facing arrow).
 4. Configure the following on the **Edit Firewall Rule** page:
     * **Action**: `Pass`
     * **Interface**: `VLANSERVER` or the name of your interface
     * **Protocol**: {Any` (to allow all) * **Source**: {Any` * **Destination**: {Any` * **Description**: `Allow all traffic from VMNet`

 <img width="1153" height="778" alt="Sans titre" src="https://github.com/user-attachments/assets/94b1c50d-21e3-4d32-8a1a-cc13d729fd3e" />

> **Note:** In the image above, the protocol might show `TCP` by default. Be sure to change it to `Any` to allow all types of traffic, as shown in the final result.

5.  Click **Save** at the bottom of the page.
6.  The new rule will now appear in the list for your `VLANSERVER` interface.

<img width="1195" height="354" alt="Sans titre" src="https://github.com/user-attachments/assets/01aaaab2-ab59-4b77-8c47-2b5430a48ef7" />

7.  An **Apply Changes** button will appear. Click it to activate the new rule.


***


## 8. Configuring a DHCP Server

 Lastly, let's set up pfSense to assign IP addresses to your virtual machines on this new VLAN automatically.

 1. Select **Services > DHCP Server**.
 2. Select the new VLAN interface tab (for example, **VLANSERVER**, but you **OPT2**).

 <img width="1172" height="204"  alt="Sans titre" src="https://github.com/user-attachments/assets/10c580c0-b975-4087-952b-5325b685c653" />

 3. On your interface's configuration page, check the box labeled **Enable DHCP server on VLANSERVER interface**.
     *  To access the **Primary Address Pool** section, scroll down.
     * Establish your virtual machines' **Address Pool Range**:
         * For instance, `10.22.0.50` (From) to `10.22.0.100` (To).
 4. At the bottom of the page, click **Save**.

 <img width="1193" height="821"  alt="Sans titre" src="https://github.com/user-attachments/assets/b87a8a38-175d-455a-ad2e-c803b3dd2510" />

Your pfSense firewall is now configured, secured, and ready to serve your virtual machine network!


***

_Note: Gemini was used to assist with spelling and syntax review for this documentation._