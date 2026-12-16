# Linux Server Administration and Security Portfolio

This repository documents a series of practical IT coursework and hands-on laboratory exercises covering Linux server administration, network configuration, perimeter security, remote access, traffic analysis, and workstation security.

The work was completed as part of IT studies. The original laboratory reports are preserved in Estonian in the `docs/` directory.

## 1. Project Overview

The portfolio uses a Windows 11 and Ubuntu Server environment to study how a small enterprise network can provide addressing, name resolution, internet access, proxying, remote administration, firewall controls, and security monitoring.

The practical work includes configuring services and network interfaces, applying and testing firewall rules, connecting Windows and Linux systems, capturing network traffic, and auditing security settings. The reports combine completed configurations and tests with theoretical explanations of the technologies used.

This repository contains the original lab documents and no invented deployment scripts or claims of results beyond the coursework records.

## 2. Educational Background

The project was completed as part of IT studies through a structured set of practical laboratories. The exercises build on one another:

1. Establish network connectivity and address assignment.
2. Configure DNS and server services.
3. Apply firewall, proxy, and remote-access controls.
4. Inspect network traffic and system security.
5. Harden Linux and Windows endpoints and introduce intrusion prevention.

The documents include completed task steps, technical questions, configuration observations, testing notes, and system limitations encountered during the exercises.

## 3. Technologies and Tools

**Operating systems**

- Ubuntu Server
- Windows 11

**Server and network services**

- DHCP: `isc-dhcp-server`
- DNS: BIND 9 (`named`)
- Web proxy: Squid
- Remote administration: OpenSSH
- Firewall: `nftables`
- Intrusion prevention: Fail2ban
- Time and log services: systemd and Linux system logs

**Analysis and administration tools**

- `tcpdump` for packet capture and protocol analysis
- Windows Event Viewer and `auditpol`
- Microsoft Defender Antivirus
- Windows Defender Firewall
- SHA-256 file checksums
- Windows and Linux network diagnostic utilities

**Security concepts**

- Least-privilege access
- Network segmentation
- Static and dynamic addressing
- NAT and IP forwarding
- Firewall chains and connection tracking
- SSH key authentication
- Brute-force protection
- Audit logging and integrity checking

## 4. Practical Labs (01-10)

### 01 - Initial Network Setup

**Purpose:** Build the base network and establish routing between the Ubuntu server and Windows 11 client.

**Practical work:** The lab prepared Ubuntu Server and Windows 11, reviewed network interfaces, and used NAT and internal-network modes. A static address was configured on the Ubuntu server's internal LAN interface, and IP forwarding and NAT were studied as requirements for forwarding traffic between the private network and the wider network. The report also examined default gateways and why Ubuntu server address `192.168.50.1` was used as the Windows client gateway.

**Technologies and skills:** Ubuntu networking, network interface configuration, NAT, IP forwarding, default gateways, nftables, and private/internal network design.

**Documented outcome:** The exercise clarified which interface served internet access and which served private network communication. It also recorded that the server could not provide internet access to Windows unless forwarding and address translation were functioning.

### 02 - DHCP Server

**Purpose:** Configure automatic address assignment for the internal Windows network.

**Practical work:** The lab identified and configured the Ubuntu DHCP server interface, defined an address range of `192.168.50.150` to `192.168.50.180`, connected Windows 11 as a DHCP client, checked the address leases, and tested address-renewal behavior. The exercises also covered changing the configured range, DHCP service persistence, and the effect of stopping the DHCP service.

**Technologies and skills:** DHCP, `isc-dhcp-server`, leases, DHCP discovery and acknowledgement, static versus dynamic addressing, Windows `DHCP` client behavior, and service checks.

**Documented outcome:** The report documents automatic address assignment and explains that the router address should remain outside the DHCP pool to preserve the default gateway.

### 03 - BIND9 DNS Server

**Purpose:** Install and configure internal DNS services for the enterprise network.

**Practical work:** The lab installed BIND 9, configured the DNS service, tested external name resolution, created an internal DNS zone, added DNS records, configured reverse DNS, and changed DNS records. It also stopped and restarted DNS service components to test the resulting client behavior and reviewed DNS logs.

**Technologies and skills:** BIND 9, `named`, DNS zones, A, NS, PTR, SOA, and forward/reverse lookup records, DNS forwarders, caching, Windows DNS configuration, and DNS troubleshooting.

**Documented outcome:** The lab verified internal and external lookup concepts and recorded that Windows could continue to connect to an IP address when name resolution was unavailable. It also documented a DNS log-file investigation where the expected reverse-zone file was not found at the stated path.

### 04 - nftables Firewall

**Purpose:** Apply firewall controls to traffic entering, leaving, and passing through the Ubuntu server.

**Practical work:** The lab reviewed existing network services and nftables rules, backed up the firewall configuration, and studied the `INPUT`, `OUTPUT`, and `FORWARD` chains. It tested DHCP and DNS access, created temporary rules for a test web service, blocked and restored HTTPS traffic, reviewed firewall counters and logs, and restored the configuration after system restarts.

**Technologies and skills:** nftables, firewall policies, INPUT/OUTPUT/FORWARD chains, connection tracking, established and related traffic, TCP/UDP filtering, service ports, rule backups, counters, and logs.

**Documented outcome:** The report records successful DHCP/DNS and service tests, the temporary blocking and restoration of HTTPS traffic, and the importance of restoring and rechecking persistent firewall configuration after a reboot.

### 05 - Squid Proxy Server

**Purpose:** Configure a controlled web proxy and prevent direct browser traffic from bypassing it.

**Practical work:** The lab installed and backed up Squid configuration, verified the service, allowed its TCP port in nftables, and configured Windows 11 to use the proxy. It created an access-control list and deny rules for selected domains, tested blocked and allowed pages, disabled proxy settings to test bypass behavior, and reviewed Squid logs and service persistence.

**Technologies and skills:** Squid, proxy ACLs, `http_access`, TCP port `3128`, HTTP/HTTPS behavior, domain filtering, nftables `INPUT` and `FORWARD` chains, proxy logs, and direct-access blocking.

**Documented outcome:** The report confirms proxy filtering, including `TCP_DENIED/403` observations, and distinguishes a Windows-only proxy setting from an enforced network policy. It also records that direct traffic must be blocked at the firewall and that Squid restart or failure affects proxy access.

### 06 - OpenSSH Administration

**Purpose:** Establish controlled remote administration over SSH.

**Practical work:** The lab installed OpenSSH, allowed SSH through nftables, created a restricted SSH user, configured `AllowUsers`, and connected from Windows 11. It created an SSH key pair on Windows, added the public key to Ubuntu, tested key-based login, and disabled password authentication after verifying key access. It also considered source-IP restriction and a DHCP reservation for the administrator workstation.

**Technologies and skills:** OpenSSH, SSH key-pair authentication, `authorized_keys`, `AllowUsers`, password authentication controls, firewall source restrictions, DHCP reservations, SSH logs, and `journalctl`.

**Documented outcome:** The report states that key-based SSH access was established and that password authentication was disabled in the SSH configuration. It emphasizes verifying key authentication before disabling passwords and reviewing SSH restrictions after reboot.

### 07 - Network Traffic Analysis

**Purpose:** Capture and interpret network traffic from the lab environment.

**Practical work:** The lab installed `tcpdump`, selected LAN and WAN interfaces, captured live traffic, and analyzed ICMP, DNS, DHCP, TCP handshakes, HTTP, HTTPS, SSH, proxy, and blocked traffic. It saved captured data in a PCAP file and replayed selected protocol filters from the recording.

**Technologies and skills:** `tcpdump`, packet filtering, ICMP, DNS, DHCP, TCP SYN/SYN-ACK/ACK, HTTP and HTTPS, SSH encryption, Squid traffic, PCAP files, and privacy-aware packet capture.

**Documented outcome:** The report compares readable and encrypted traffic. ICMP, DNS, DHCP, and HTTP packet content were described as readable in the exercises, while HTTPS and SSH content were not readable through the capture. The recorded proxy traffic was captured on the Squid service port.

### 08 - Ubuntu Security Hardening

**Purpose:** Perform a baseline security audit of Ubuntu Server.

**Practical work:** The lab reviewed operating-system and kernel versions, local accounts and administrative access, password settings, running services, listening TCP/UDP ports, SSH configuration, system-file permissions, and package update settings. It used SHA-256 checksums to test file integrity, reviewed system logs, and recorded the service and security status after the audit.

**Technologies and skills:** Linux account and sudo groups, UID values, least privilege, `systemctl`, listening-port review, SSH auditing, `/etc/shadow`, SHA-256 integrity checks, package updates, unattended upgrades, and system security logs.

**Documented outcome:** The report records a checksum mismatch for a modified file and discusses the risk of unwanted service exposure, outdated kernels, excessive privileges, and weak SSH access controls. It does not claim that every hardening configuration was applied; the report distinguishes controls that were already present from settings addressed during the lab.

### 09 - Windows Security Hardening

**Purpose:** Review and strengthen the security configuration of Windows 11.

**Practical work:** The lab reviewed system and network settings, local accounts, standard and administrator groups, local password and account-lockout policies, Microsoft Defender Antivirus, Windows Defender Firewall profiles and rules, audit-policy configuration, Event Viewer, and failed sign-in events.

**Technologies and skills:** Windows account management, User Account Control, least-privilege use, password and lockout policies, Microsoft Defender, Windows Firewall inbound/outbound rules, `auditpol`, Event Viewer, and Windows security events.

**Documented outcome:** The report documented the normal difference between Event IDs `4624` and `4625`, associated failed sign-ins with source account and time information, and noted that a failed login is not automatically proof of a malicious attack. It recorded that no problems were identified in the listed baseline checks.

### 10 - Fail2ban and Intrusion Prevention

**Purpose:** Add automated protection against repeated SSH authentication failures.

**Practical work:** The lab reviewed SSH authentication logs, installed Fail2ban, enabled and examined an SSH jail, studied its filter and nftables ban action, and tested failed SSH authentication from the Windows client. It tested automatic and manual blocking, inspected blocked traffic with `tcpdump`, removed the block with Fail2ban, and checked service and configuration persistence after restart.

**Technologies and skills:** Fail2ban, SSH logs, jails, filters, `maxretry`, `findtime`, `bantime`, systemd backend, ban actions, nftables integration, manual unbanning, packet capture, and intrusion-event analysis.

**Documented outcome:** The report recorded working SSH restrictions, jail activation, authentication failures, nftables blocking, traffic interruption, manual unblocking, and restored SSH access. It also records that automatic blocking did not work as expected during one test, while a manual ban and subsequent unban worked.

## 5. Linux Server Administration

The Linux administration work is centered on Ubuntu Server setup and ongoing service management. Completed practical areas include:

- Managing network interfaces and static addressing.
- Configuring and checking DHCP, DNS, Squid, OpenSSH, nftables, and Fail2ban services.
- Reviewing running services and listening ports.
- Creating and managing users and administrative privileges.
- Checking package updates, unattended upgrades, system logs, and file permissions.
- Verifying service behavior after configuration changes and reboots.

The original reports present these tasks as educational labs rather than as a production server deployment.

## 6. Networking and Infrastructure

The lab environment includes a private internal network and a separate server interface for external connectivity. The coursework covers:

- NAT and private-address-to-public-address translation.
- IP forwarding between network interfaces.
- Static and dynamic IP addressing.
- DHCP reservation and lease management.
- Internal DNS zones and reverse DNS.
- TCP and UDP service behavior.
- Squid as an application-layer network proxy.
- Windows-to-Ubuntu routing and gateway selection.

The practical exercises demonstrate how addressing and naming services depend on both service configuration and firewall policy.

## 7. Firewall and Network Security

nftables was used to control service access and direct network traffic. The reports cover `INPUT`, `OUTPUT`, and `FORWARD` chains, connection states, service ports, rule backups, counters, and logs.

Key practical security concepts demonstrated include:

- Restricting access to required service ports.
- Separating server-destination traffic from traffic forwarded by the server.
- Using connection-state rules for established and related traffic.
- Limiting direct internet access when a proxy is required.
- Backing up and restoring firewall configuration.
- Investigating blocked traffic with firewall logs and packet captures.

## 8. SSH and Remote Administration

The SSH lab demonstrates a progression from basic OpenSSH connectivity to key-based authentication and source restrictions:

- Installing OpenSSH on Ubuntu Server.
- Enabling the SSH service through nftables.
- Creating a limited SSH account.
- Restricting permitted SSH users.
- Adding public-key authentication.
- Verifying key authentication before disabling passwords.
- Restricting SSH access to a known administrator address.
- Reviewing authentication records in system logs.

The exercises also explain that a DHCP reservation can reduce the risk of firewall rules becoming invalid when a client address changes.

## 9. Linux and Windows Security Hardening

### Ubuntu Server

The Ubuntu audit reviewed user accounts, sudo access, password configuration, active services, listening ports, SSH settings, critical-file permissions, software updates, unattended upgrades, and system logs. The work reflects the principle of least privilege and emphasizes review of the server attack surface.

### Windows 11

The Windows audit reviewed local accounts and groups, administrator usage, password and account-lockout policies, Microsoft Defender, Windows Firewall profiles and rules, audit settings, Event Viewer, and failed sign-in events. The exercises promote standard user accounts for daily work and limited use of administrator privileges.

## 10. Network Traffic Analysis

`tcpdump` was used to capture and filter network traffic. The traffic-analysis lab separates protocols according to whether their payload is readable in a normal packet capture:

| Protocol or service | Port/protocol | Content observed |
| --- | --- | --- |
| ICMP | IP protocol | Connectivity and echo information |
| DNS | TCP/UDP 53 | Name-resolution traffic |
| DHCP | UDP 67/68 | Address-assignment traffic |
| HTTP | TCP 80 | Readable web-request content |
| HTTPS | TCP 443 | Encrypted payload through a Squid proxy |
| SSH | TCP 22 | Encrypted remote-session traffic |
| Squid | TCP 3128 | Proxy traffic |

The exercises also explain privacy and security risks associated with packet captures that may contain identifiable or sensitive information.

## 11. Fail2ban and Intrusion Prevention

Fail2ban was introduced to detect repeated SSH authentication failures and apply temporary or manual IP restrictions.

The lab examined:

- SSH authentication logs.
- Jail and filter configuration.
- `maxretry`, `findtime`, and `bantime`.
- The systemd backend.
- nftables as a ban action.
- Automatic and manual ban behavior.
- Packet capture and firewall evidence.
- Unbanning and restoration of SSH access.
- Service persistence after restart.

The report also identifies limitations: a busy server or distributed attacks from many addresses can create log volume and operational challenges. The completed test observed a difference between automatic and manual blocking, with manual blocking and unblocking working as documented.

## 12. Skills Demonstrated

- Linux server service administration
- Windows 11 and Ubuntu network integration
- DHCP, DNS, proxy, SSH, firewall, and intrusion-prevention configuration
- Network interface and routing troubleshooting
- TCP and UDP protocol understanding
- nftables chain and connection-state concepts
- SSH key-based authentication and remote access control
- Linux and Windows account security
- Firewall policy backup and verification
- Packet capture and protocol analysis
- Security log interpretation
- Security-audit documentation
- Least-privilege and attack-surface assessment
- Controlled testing and recovery after configuration changes

## 13. Project Structure

```text
linux-server-security-lab/
|-- README.md
`-- docs/
    |-- 01-initial-setup-1.docx
    |-- 02-initial-setup-2.docx
    |-- 03-dns-server.docx
    |-- 04-firewall.docx
    |-- 05-squid-proxy.docx
    |-- 06-openssh-administration.docx
    |-- 07-network-traffic-analysis.docx
    |-- 08-ubuntu-hardening.docx
    |-- 09-windows-hardening.docx
    `-- 10-fail2ban.docx
```

The ten `.docx` files are the original coursework reports and are intentionally preserved.

## 14. Key Takeaways

- Server administration requires coordinated addressing, routing, naming, firewall, and service configurations.
- Network controls must be tested from both the server and client perspective.
- Firewall backups and reboot checks are important because a valid configuration may not persist or activate as expected.
- Proxying provides policy control, but direct access must also be constrained at the network layer to prevent bypass.
- SSH should be restricted to authorized users and sources, and key-based authentication should be verified before password login is disabled.
- Security depends on least privilege, patching, audit logs, minimal attack surface, and regular service review.
- Packet analysis can confirm protocol behavior and rule outcomes, but encrypted protocols do not expose their application payload.
- Intrusion-prevention tools must be monitored because authentication failures can come from users or service issues as well as attacks.
- Hardening is more than a set of isolated settings: each change must be evaluated for impact on service availability and system behavior.
