# 🔐 Reverse Shell Detection Lab

## Overview
Simulated a reverse shell attack in an isolated VM lab 
and built detection rules to identify suspicious outbound traffic.

## 🛠️ Tools Used
- Kali Linux — Attacker Machine
- Ubuntu — Victim Machine  
- Netcat — Reverse Shell Payload
- Wireshark — Traffic Capture & Analysis
- Snort — Intrusion Detection Rule

## 🖥️ Lab Setup
| Machine | OS | IP Address |
|---|---|---|
| Attacker | Kali Linux | 192.168.56.102 |
| Victim | Ubuntu | 192.168.56.103 |

Both VMs on isolated Host-Only Network (no internet exposure)

## ⚔️ Attack — How Reverse Shell Works
1. Attacker starts Netcat listener on port 4444
2. Victim machine executes bash reverse shell command
3. Victim connects OUTBOUND to attacker (bypasses firewall)
4. Attacker gains remote shell access to victim

## 🔍 Detection — Traffic Analysis (Wireshark)
Suspicious indicators found:
- Outbound connection to non-standard port 4444
- Persistent TCP session between both machines
- Plaintext commands visible in TCP stream (whoami, pwd, ls)
- Shell traffic captured and analyzed in Wireshark

## 🛡️ Detection Rule (Snort IDS)
alert tcp any any -> any 4444 (msg:"Reverse Shell Detected on Port 4444"; sid:1000001; rev:1;)

## 📸 Screenshots
See the /screenshots folder for full lab evidence.

## 📚 Key Learning
Reverse shells bypass inbound firewalls by making the 
VICTIM connect outward to the attacker. Detection requires 
monitoring outbound traffic on non-standard ports.
