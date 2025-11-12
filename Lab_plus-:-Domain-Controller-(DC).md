# Lab Definition

**Author** : Nathan Colson, Arnaud Vandermeulen and Simon Dierickx

**Date** : 10/11/2025

## What is a Domain Controller : 
A domain controller is a server that responds to security authentication requests within a Windows Server domain. The DC is the central repository for computers, users and security information. 

### Roles & Responsibilities of Domain Controllers : 

* **Authentication & Authorization :**
>The Domain Controller control and can authenticate the users and computers within a domain. When a user try to log in, the DC check their credential and others information's and accept or denied this connection.
>The DC can authorize, users or computers based on policies and group memberships.

* **Centralized Management :**
>The DC give/centralized a point of management, this centralization simplifies administrative task like create a user account, reset password and manage group policies. 

* **Replication and Redundancy :**
>The DC is used to replicate data among themselves. With that, every DC about one domain have the same information. This thing, improves fault tolerance and information security. 

* **Security and Policy Enforcement :**
>DCs enforce security policies across the network. They manage Group Policy Objects (GPOs), to defined the security settings and the configurations for users and computers.

* **Directory Services :**
>The DC gives some directory services through Active Directory (AD). AD is a directory service that stores information about network

### Key Components of Domain Controllers : 

* **Active Directory (AD) :**
> 