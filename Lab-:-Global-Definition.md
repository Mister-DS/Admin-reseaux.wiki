# Global Definition

---

## 1. Infrastructure & Virtualization (Proxmox)

**Hypervisor (Proxmox VE)**: System for creating and managing virtual machines (VMs). It interconnects VMs with each other and with the external network. It is a bare-metal system.

**Linux Bridge**: Acts as a virtual switch. Connecting a VM interface to a bridge is equivalent to plugging a cable into a physical switch.

**VLAN Aware**: Option on a Linux Bridge allowing the switch to support multiple Layer 2 zones through VLAN tag recognition.

**Proxmox Cluster**: Group of multiple hypervisors managed as a single entity. Its advantages include:
- **Load Balancing**: VM distribution to optimize CPU/RAM
- **High Availability (HA)**: Automatic VM restart on another node in case of failure
- **Centralized Management**: Single web interface to manage everything
- **Scalability**: Easy to add or remove hypervisors

**Live Migration**: Moving a VM from one hypervisor to another without service interruption. Imperatively requires shared storage so the disk doesn't need to be copied (only RAM is transferred).

**VirtIO**: High-performance virtual hardware (Disk and Network) requiring specific drivers on Windows:
- `vioscsi` for disk
- `NetKVM` for network

---

## 2. Network & Firewall (pfSense)

**pfSense**: Firewall and virtual router used to segment networks and provide services like DHCP.

**WAN (Wide Area Network)**: Interface connected to the external/public network (Internet).

**MGM (Management)**: Administration network for managing the firewall and hypervisors.

**VMNet (Virtual Machine Network)**: Network dedicated to virtual machines, requiring a VLAN.

**VLAN (Virtual Local Area Network)**: Logical network segmentation (e.g., Tag 220). Requires a virtual interface on pfSense and a firewall rule ("Pass") to allow traffic.

**DHCP (Dynamic Host Configuration Protocol)**: Service configured on pfSense to automatically assign IPs.

> **Critical Rule**: Never enable it during initial CLI configuration, only via the Web interface on the dedicated VLAN.

**Jumbo Frames (MTU 9000)**: Packet size configuration on the SAN network bridge to optimize iSCSI traffic.

---

## 3. Storage (SAN & Disks)

| Type | Description | Access Level |
|------|-------------|--------------|
| **DAS** | Local storage directly attached to the server | Block (local) |
| **NAS** | Network-accessible storage (NFS/CIFS) | File |
| **SAN** | High-speed network dedicated to storage | Block (remote) |

**iSCSI**: SAN protocol running on standard TCP/IP networks.

**LUN (Logical Unit Number)**: Logical storage space presented by the SAN to hypervisors (raw disk).

**ZFS**: Modern filesystem combining volume management and filesystem. Offers:
- Built-in RAID (Mirror)
- Error correction
- Compression
- Snapshots
- *Used for local storage*

**LVM (Logical Volume Manager)**: Standard Linux tool for flexible partition management. Lighter than ZFS. *Used on top of iSCSI for shared storage.*

**Shared (Checkbox)**: Critical option when creating LVM storage indicating that the disk is simultaneously accessible by multiple nodes, enabling migration.

---

## 4. Active Directory (Theory & Concepts)

**Active Directory Domain Services (AD DS)**: Central database storing network resources (users, computers, groups, policies).

**Domain Controller (DC)**: Server hosting the AD DS role. It manages the domain security lifecycle.

### Authentication vs Authorization

| Concept | Description | Mechanism |
|---------|-------------|-----------|
| **Authentication** | Identity verification (Prove who you are) | Kerberos protocol |
| **Authorization** | Permission verification (Define what you're allowed to do) | ACLs |

**Global Catalog (GC)**: Partial read-only copy of all objects in the entire forest. Essential for cross-domain searches and universal authentication.

**Multi-Master Model**: Standard model where a change initiated on any DC is replicated to all others.

**GPO (Group Policy Object)**: Virtual collection of configuration settings (e.g., password complexity, wallpaper) centrally managed and applied to users and computers.

**SYSVOL**: Shared folder accessible to domain users, automatically created on the DC (contains scripts and GPOs).

**Security Principal**: AD object that can be authenticated or assigned rights (user, computer, group).

**NTP (Windows Time Service)**: Service synchronizing system clock with an accurate time source.

---

## 5. The 5 FSMO Roles (Flexible Single Master Operations)

> These roles are **exceptions to the multi-master model**; they require a single master.

### A. Forest-Level Roles (1 per Forest)

#### Schema Master
- **Function**: Manages AD structure (classes, attributes). Only it can write to the Schema partition.
- **If it fails**: Impossible to modify the structure (e.g., install Exchange)

#### Domain Naming Master
- **Function**: Manages adding/removing domains and partitions in the forest.
- **If it fails**: Impossible to add or remove a domain

### B. Domain-Level Roles (1 per Domain)

#### RID Master
- **Function**: Allocates blocks (pools) of relative identifiers (RID) to other DCs.
- **Formula**: `Final SID = Domain ID + RID`
- **If it fails**: Object creation fails once the DC's local pool is exhausted

#### PDC Emulator
Role with multiple responsibilities:
- Authoritative time source (NTP) for the domain
- Priority target for GPO modifications
- Manages account lockouts and urgent password replication
- Manages compatibility with NT4 clients
- **If it fails**: Time synchronization issues, password update delays

#### Infrastructure Master
- **Function**: Updates "phantom" references when objects are moved between domains.
- **Constraint**: Must not be on a Global Catalog server (unless all DCs are GC)

---

## 6. Monitoring & Protocols

**SNMP (Simple Network Management Protocol)**: Protocol for collecting information about network equipment.

**SNMP Agent (snmpd)**: Service installed on machines (hypervisors) to expose system metrics.

**OIDs / MIBs**: Key SNMP concepts:
- **OID**: Object Identifiers
- **MIB**: Management Information Bases

**LibreNMS**: Open-source monitoring solution based on:
- Nginx
- MariaDB
- PHP
- Uses SNMP to discover infrastructure

---

## 7. Specific Procedures (Commands & Actions)

### FSMO Role Transfer

```powershell
# Normal FSMO role transfer
Move-ADDirectoryServerOperationMasterRole -Identity <Target_DC> -OperationMasterRole <Role>

# Forced seizure if original server is permanently down
Move-ADDirectoryServerOperationMasterRole -Identity <Target_DC> -OperationMasterRole <Role> -Force
```

### Proxmox Cluster

**Join Information**: Encrypted code generated by the first cluster node, required to allow the second node to join.
