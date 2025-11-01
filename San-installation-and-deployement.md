# Installation of a san connected to our 2 hypervisor, working with ISCI

## Introduction

In this lab, we will continue from our initial setup to build a high-availability Proxmox cluster. This involves connecting our two Proxmox servers so they function as a single entity and configuring shared storage to allow for advanced features like live migration.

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


