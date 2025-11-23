# Guide: Installation and Configuration of the Second Hypervisor (hyps2202)

**Author** : Nathan Colson, Arnaud Vandermeulen and Simon Dierickx

**Date** : 22/11/2025

This guide details the steps to install and prepare the second Proxmox node (`hyps2202`), which is essential for creating the cluster.

---

## 1. System Installation (OS)

The installation process is identical to the first node, with the exception of the network configuration, which must be unique to avoid IP conflicts.

1.  **Boot**: Start the VM on the Proxmox ISO and select **"Install Proxmox VE (Graphical)"**.
2.  **Target Disk**: Select the **8 GiB** system disk (`/dev/vda` or similar).
    > **Important:** Do not touch the other disks (e.g., 16 GiB); they will be used for shared ZFS storage later.
3.  **Basic Configuration**: Confirm the country, timezone, and `root` password.

### Network Configuration

This is the critical step. You must assign a distinct IP address to the second node (Rule: Node 1 IP + 100).

Fill in the fields as follows for **Node 2**:

* **Hostname (FQDN)**: `hyps2202.lab.ephec-ti.be`
* **IP Address (CIDR)**: `172.31.80.122/24` (Note the `.122`)
* **Gateway**: `172.31.80.254`
* **DNS Server**: `172.31.80.254`

Once the installation is complete, the system will reboot automatically.

---

## 2. Network Configuration (Linux Bridges)

Once rebooted, log in to the web interface (`https://172.31.80.122:8006`) to configure the dedicated networks.

We need to create three specific bridges. Go to **System > Network** and click **Create > Linux Bridge**.

<img width="600" alt="Blank Linux Bridge creation dialog" src="image_ec9b3b.png" />

Configure the bridges as follows:

### A. Storage Bridge (`san`)
This network is dedicated to iSCSI/SAN traffic.
* **Name**: `san`
* **IPv4/CIDR**: `10.250.0.122/24` (Dedicated storage IP)
* **Bridge ports**: `ens21` (Interface connected to `stuSan`)
* **MTU**: `9000` (Jumbo Frames for performance)

### B. Migration Bridge (`mig`)
This network handles cluster communication and VM migration.
* **Name**: `mig`
* **IPv4/CIDR**: `10.250.1.122/24` (Dedicated migration IP)
* **Bridge ports**: `ens20` (Interface connected to `stuMig`)

### C. Virtual Machine Bridge (`vmnets`)
This bridge acts as a virtual switch for your VMs.
* **Name**: `vmnets`
* **IPv4/CIDR**: Leave empty (No IP).
* **Bridge ports**: `ens19` (Interface connected to `stuVmNet`)
* **VLAN aware**: **Checked** (Mandatory for network segmentation)

<img width="700" alt="Configuration of vmnets bridge with VLAN aware checked" src="image_ec2a98.png" />

Click **Apply Configuration** at the top of the window to activate these networks.

You should see the following result with all bridges active:

<img width="1079" alt="System > Network tab on hyps2202 showing the list of active bridges" src="image_ec9edd.png" />

---

## 3. Storage Configuration (ZFS)

Just like the first node, we need to configure a performant local storage space for this node's VMs. We will use the two remaining 16 GiB disks to create a redundant pool.

1.  Log in to the web interface of **hyps2202**.
2.  Navigate to **Disks > ZFS** in the left menu.
3.  Click the **Create: ZFS** button.
4.  Configure the new ZFS pool with the following settings:
    * **Name**: `ZFS`
    * **RAID Level**: `Mirror` (RAID 1 for redundancy)
    * **Compression**: `on` (Recommended to save space)
    * **Disks**: Select the two available 16 GiB disks (usually `/dev/vdb` and `/dev/vdc`)
5.  Click **Create**.

You should see the status change to **ONLINE**, indicating the mirror is active.

<img width="1079" alt="ZFS Status showing the Mirror-0 is online" src="image_ec1edc.png" />

---

## 4. Final Validation (Connectivity)

Before attempting to create or join a cluster, it is vital to verify that the new node can communicate correctly with the rest of the infrastructure.

1.  Open the **Shell** of **hyps2202**.
2.  **Ping the Gateway**:
    Type the command:
    ```bash
    ping 172.31.80.254
    ```
    <img width="720" alt="Ping result from hyps2202 to the gateway" src="image_ecad9e.png" />

3.  **Ping the First Node** (Critical for clustering):
    Type the command:
    ```bash
    ping 172.31.80.22
    ```
    <img width="720" alt="Ping result from hyps2202 to the first node hyps2201" src="image_ecad67.png" />

If both pings are successful, your second hypervisor (`hyps2202`) is fully installed, configured, and ready to join the cluster!

***

_Note: Gemini was used to assist with spelling and syntax review for this documentation._