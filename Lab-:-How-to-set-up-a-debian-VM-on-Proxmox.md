# How to set up a Pfsense Firewall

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

