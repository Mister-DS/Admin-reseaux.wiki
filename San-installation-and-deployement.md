# Installation of a san connected to our 2 hypervisor, working with ISCI

## Introduction

In this lab, we will continue from our initial setup to build a high-availability Proxmox cluster. This involves connecting our two Proxmox servers so they function as a single entity and configuring shared storage to allow for advanced features like live migration.

## Core Concepts

### What is a Proxmox Cluster?

A cluster is a group of multiple Proxmox hypervisors that are connected and managed as a single system. Unlike other solutions like VMware, Proxmox does not require a separate, dedicated management tool. The key benefits of creating a cluster include:

Load Balancing: Virtual machines (VMs) can be distributed across different hypervisors to optimize the use of system resources (CPU, RAM).

High Availability: If one hypervisor (node) fails, its VMs can be automatically migrated and restarted on another hypervisor in the cluster.
