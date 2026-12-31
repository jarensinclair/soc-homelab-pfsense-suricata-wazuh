# Virtualized SOC & Network Security Home Lab

## Overview
Engineered an isolated, multi-VM Security Operations Center (SOC) lab in Oracle VirtualBox (`192.168.1.0/24`) to simulate a realistic two-stage attack chain network reconnaissance followed by an SSH brute-force intrusion attempt and perform end-to-end packet analysis, network intrusion detection, and SIEM triage.

## Lab Architecture (`192.168.1.0/24`)
* **Firewall & Router (`192.168.1.1`):** pfSense CE 2.7.2 configured with dual network interfaces (NAT WAN + isolated `LAN_Net` internal switch).
* **Network IDS (`le1` LAN Interface):** Suricata running on pfSense with Emerging Threats (`ETOpen`) rule sets enabled.
* **SIEM Server (`192.168.1.100`):** Wazuh 5.x deployed on Amazon Linux 2023 monitoring host authentication and security telemetry (`wazuh-events-v5*`).
* **Attacker Workstation (`192.168.1.101`):** Kali Linux running Nmap and Wireshark.

## Attack Chain & SOC Triage Workflow
1. **Stage 1 — Reconnaissance & Packet Capture (Wireshark):**
   * Executed TCP SYN stealth scans (`nmap -sS -A`) from Kali (`192.168.1.101`) against lab hosts (`192.168.1.100` / `192.168.1.1`).
   * Captured 3,600+ raw packets and applied Wireshark display filters (`ip.addr == 192.168.1.101 && ip.addr == 192.168.1.100 && tcp.flags.syn == 1`) to isolate 1,237 sequential TCP SYN probes and OS-fingerprinting packets.
2. **Stage 2 — Network Intrusion Detection & Noise Filtering (pfSense + Suricata):**
   * Executed HTTP service enumeration (`nmap -sV --script=http-title 192.168.1.1`) against the pfSense gateway.
   * Filtered out false-positive `SURICATA QUIC` browser traffic to isolate Priority 1 `ET SCAN Possible Nmap User-Agent Observed` (`GID:SID 1:2024364`) alerts.
3. **Stage 3 — SSH Brute-Force Simulation & SIEM Triage (Wazuh):**
   * Pivoted to an automated SSH credential brute-force attack (`nmap -p 22 --script ssh-brute 192.168.1.100`).
   * Investigated the resulting 429-event authentication failure spike in Wazuh Discover (`system-auth`), confirming repeated `Failed password` attempts (`sshd-session`) originating from `192.168.1.101`.

## Evidence & Screenshots
### 1. Wireshark TCP SYN Packet Capture
![Wireshark SYN Scan](images/wireshark-syn-scan.png)
Figure 1: Filtered Wireshark capture (ip.addr == 192.168.1.101 && ip.addr == 192.168.1.100 && tcp.flags.syn == 1) isolating 1,237 sequential TCP SYN probes and OS-fingerprinting packets from Kali Linux (192.168.1.101) targeting the Wazuh server (192.168.1.100).

### 2. pfSense Suricata IDS Alert Triage
![pfSense Suricata Alerts](images/pfsense-suricata-alerts.png)
Figure 2: pfSense Suricata Alerts view filtered for ET SCAN after tuning out noisy QUIC browser traffic, isolating Priority 1 ET SCAN Possible Nmap User-Agent Observed (GID:SID 1:2024364) alerts triggered by Nmap HTTP enumeration against 192.168.1.1.

### 3. Wazuh SIEM SSH Brute-Force Detection
![Wazuh SSH Brute Force](images/wazuh-ssh-bruteforce.png)
Figure 3: Wazuh Discover dashboard (wazuh-events-v5*) filtered by attacker IP 192.168.1.101, capturing a 429-event telemetry spike and expanded sshd-session authentication failure logs (Failed password for invalid user guest) during the nmap --script ssh-brute attack.
