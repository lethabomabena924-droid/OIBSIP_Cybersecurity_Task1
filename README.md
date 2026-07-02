# OIBSIP Cybersecurity Task 1 – Basic Network Scanning with Nmap

## Project Overview

This project was completed as part of the Oasis Infobyte Cybersecurity Internship.

The objective of this task was to perform basic network reconnaissance using Nmap to identify active hosts, open ports, and running network services on a Linux virtual machine. The project demonstrates how network scanning is used by cybersecurity professionals to discover exposed services and assess the security posture of a system.

---

## Objective

- Install and configure Nmap.
- Identify the IP address of the target system.
- Perform a basic port scan.
- Detect running services and their versions.
- Analyze the scan results.
- Document findings professionally.

---

## Tools Used

- Ubuntu 24.04.4 LTS
- Oracle VirtualBox 7.2.12
- Nmap 7.94SVN
- OpenSSH Server
- Linux Terminal

---

## Lab Environment

- Host Operating System: Windows 11 Pro
- Virtual Machine: Ubuntu 24.04.4 LTS
- Network Type: VirtualBox NAT
- Target IP Address: 10.0.2.15

---

## Scans Performed

### Basic Scan

```bash
nmap 10.0.2.15
