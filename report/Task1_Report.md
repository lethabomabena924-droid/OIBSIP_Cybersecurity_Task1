# Security Assessment Report

## Basic Network Scanning with Nmap

Prepared by: Lethabo Mabena

Date: July 2026

## Executive Summary

A basic network security assessment was performed on an Ubuntu 24.04.4 LTS virtual machine using Nmap. The assessment identified one active network service running on TCP port 22 (SSH). Service version detection confirmed that the system was running OpenSSH 9.6p1. No unnecessary open ports were identified during the assessment, indicating a minimal attack surface.

## Scope

The assessment focused on the Ubuntu virtual machine hosted in Oracle VirtualBox.

Target IP Address:

10.0.2.15

The following activities were performed:

- Host discovery
- Port scanning
- Service detection
- Service version detection
- Basic operating system identification


## Methodology

The following methodology was used during the assessment:

1. Verified network connectivity by identifying the target IP address.
2. Performed a basic Nmap scan to identify open TCP ports.
3. Enabled the SSH service on the Ubuntu virtual machine.
4. Re-ran the scan to verify that port 22 was open.
5. Performed service version detection using the `-sV` option.
6. Performed an aggressive scan using the `-A` option to gather additional information about the target system.
7. Recorded and analyzed all scan results.



## Findings

The following observations were made during the assessment:

### Finding 1 – Open SSH Port

- Port: 22/TCP
- Service: SSH
- Software: OpenSSH
- Version: 9.6p1 Ubuntu 3ubuntu13.16
- Status: Open

The SSH service was accessible and correctly identified by Nmap. No additional TCP ports were found to be open during the assessment.


## Risk Assessment

The assessment identified only one open network service, SSH, which is commonly used for secure remote administration.

Because SSH allows remote access, it should be protected using strong passwords or SSH key authentication. Systems should also be kept up to date with security patches, and firewall rules should restrict SSH access to trusted users whenever possible.

Overall Risk Level: Low


## Recommendations

The following recommendations are provided to improve the security of the system:

- Keep Ubuntu updated with the latest security patches.
- Use SSH key-based authentication instead of passwords where possible.
- Disable root login over SSH.
- Configure a firewall to restrict SSH access to trusted hosts.
- Regularly review open ports and running services.


## Conclusion

The Nmap assessment successfully identified the services running on the Ubuntu virtual machine.

Only the SSH service was exposed, and no unnecessary open ports were detected. The system demonstrated a relatively small attack surface, making it a good example of a securely configured Linux installation.

This assessment also demonstrated the use of Nmap for network reconnaissance, service enumeration, and basic security analysis.

