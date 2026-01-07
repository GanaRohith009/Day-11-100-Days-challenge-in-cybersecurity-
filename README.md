# Day-11-100-Days-challenge-in-cybersecurity-
# Day 11: Lab Architecture & Environment Setup

**Date:** 2026-01-07
**Topic:** Virtualization, Dual Boot, and Live Boot

## 📝 Overview
On Day 11, I focused on the infrastructure required for a secure ethical hacking lab. The goal was to understand how to isolate attacking machines from personal data and how to gain direct hardware access when necessary.

## 🛠️ Key Concepts

### 1. Virtualization
The process of creating a software-based representation of an operating system using a Hypervisor.
* **Type Used:** Type 2 (Hosted) - specifically [VirtualBox/VMware].
* **Primary Use:** Malware Analysis & General Testing.
* **Key Mechanic:** **Snapshots**. This allows the state of the machine to be saved and reverted. If a malware sample encrypts the VM, it can be restored to a clean state in seconds.

### 2. Dual Booting
Installing two operating systems on a single drive, managed by a bootloader (GRUB).
* **Primary Use:** Password Cracking & Wireless Attacks.
* **Key Mechanic:** **Direct Hardware Access**. Unlike a VM, the OS can communicate directly with the GPU and Network Interface Card (NIC), removing the latency and driver issues often found in virtualization.

### 3. Live Boot
Running a full OS from removable media (USB) and System RAM.
* **Primary Use:** Digital Forensics & Anonymity.
* **Key Mechanic:** **Amnesic/Non-Persistent**. The OS loads into RAM. On shutdown, the RAM is flushed. No data is written to the host HDD, preserving file timestamps and evidence integrity.

## 📊 Comparison Table

| Feature | Virtual Machine | Dual Boot | Live Boot |
| :--- | :--- | :--- | :--- |
| **Isolation** | High (Sandboxed) | Low (Shared Drive) | High (RAM only) |
| **Performance** | Medium (Shared Resources) | Native (Full Power) | Native (Limited by USB speed) |
| **Persistance** | Yes (Virtual Disk) | Yes (HDD Partition) | No (Default) |
| **Best For** | Malware Analysis | Wi-Fi/Hash Cracking | Forensics/Privacy |

## 📚 Resources
* [Link to Hypervisor Documentation]
* [Link to Kali Linux Live Boot Guide]
