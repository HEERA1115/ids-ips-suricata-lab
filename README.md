# IDS/IPS Lab with Suricata

Intrusion Detection and Prevention using Suricata on pfSense in Oracle VirtualBox.

## Lab Setup
| Device | Role | IP Address |
| --- | --- | --- |
| pfSense | Firewall + Suricata IDS/IPS | 192.168.10.1 |
| Debian | Target system | 192.168.10.100 |
| Kali Linux | Attacker system | 192.168.2.103 |

## What I Did
- Installed Suricata package on pfSense
- Enabled Suricata on LAN and OPT1 interfaces
- Downloaded and enabled ET Open rulesets
- Ran attacks from Kali Linux (port scan, ping)
- Verified alerts in Suricata logs
- Enabled IPS mode to block detected traffic

## Testing
- Nmap scan from Kali was detected and alerted
- Blocked IP appeared in Suricata Block list
- Further traffic from attacker was dropped

## Skills Learned
- IDS vs IPS concepts
- Suricata installation and configuration
- Rulesets and alert tuning
- Reading and analysing security logs
- Attack simulation with Kali Linux
