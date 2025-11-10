# Proxmox AD and FSMO

**Author** : Nathan Colson, Arnaud Vandermeulen and Simon Dierickx

**Date** : 10/11/2025


***

## Introduction

In this lab, we will continue from our initial setup to config a Active Directory. The goal is to install a second Active Directory, move certain files from the first AD to the second, shut it down, and observe the behavior.

## Infrastructure Overview 
The diagram below illustrates the target network infrastructure you will build.

## Core Concept 

### What is a Domain Controller : 
A domain controller is a server that responds to security authentication requests within a Windows Server domain. DC is the central repository for computers, users and security information for a domain. 

The others [Lab+ : Domain Controller (DC)](https://github.com/Mister-DS/Admin-reseaux/wiki/Lab_plus-:-Domain-Controller-(DC))

## Prerequisites

Before we start the Lab, we need to read three files and understand this content. 

* [What is a domain controller](https://www.threatdown.com/glossary/what-is-a-domain-controller/)
* [5 FSMO Roles in Active Directory](https://www.varonis.com/blog/fsmo-roles)
* [Active Directory FSMO Role in Windows](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/fsmo-roles)

And after that we need to deploy a second Domain controller, to create AD to the one detailed in our [Lab 3 : Active Directory AD)](https://github.com/Mister-DS/Admin-reseaux/wiki/Lab-3-:-Active-Directory-(AD))


## 1. FSMO 

