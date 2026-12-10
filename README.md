# INE CTF Writeups

Walkthroughs of the CTFs and lab challenges I've completed on INE while building my skills in penetration testing and cybersecurity.

INE:
https://ine.com

<img width="1362" height="687" alt="Screenshot 2026-11-19 090109" src="https://github.com/user-attachments/assets/01eb9b89-46e1-426c-9b52-4128f3f166af" />

## About

I'm Pholoso Bokaba, a BSc Information Technology and Business Management student at the University of Free State, focused on cybersecurity and penetration testing. After completing the INE eJPT (Junior Penetration Tester) training, I'm documenting my approach to each INE CTF to sharpen my methodology and help others preparing for the same path.

## Writeup Index

| # | CTF Name | Category | Difficulty | Key Techniques | Link |
|---|----------|----------|------------|----------------|------|
| 1 | InformationGathering| Network / Web | Easy | Nmap, Metasploit | [Read](https://github.com/PholosoBokaba/CTF-WRITEUPS/blob/PholosoBokaba-CTF-1/Information_Gathering_CTF%201.md) |
| 2 | Footprinting And Scanning| Network /Web |Easy | Nmap host discovery, service/version scanning, banner grabbing| [Read](https://github.com/PholosoBokaba/CTF-WRITEUPS/blob/PholosoBokaba-CTF-1/Footprinting_Scanning_CTF_1.md)|
| 3 | Enumeration | Network | Easy | SMB/FTP/SSH enumeration, Nmap NSE scripts, Hydra	 | [Read](https://github.com/PholosoBokaba/CTF-WRITEUPS/blob/PholosoBokaba-CTF-1/Enumeration_CTF1.md)|
| 4 | Vulnerability Assessment| Network /Web | Easy| Nessus/Nmap vuln scans, CVE research, searchsploit | [Read](https://github.com/PholosoBokaba/CTF-WRITEUPS/blob/PholosoBokaba-CTF-1/Vulnerability_Assessment_CTF1.md)|
| 5 | Networks| Network| Hard |Packet analysis (Wireshark), ARP/network-level attacks, pivoting basics |[Read](https://github.com/PholosoBokaba/CTF-WRITEUPS/blob/PholosoBokaba-CTF-1/Network-Based_Attacks.md)|
| 6 | Host-Based Attacks CTF1| Windows /PrivEsc | Medium |WebDAV exploitation, Metasploit, privilege escalation |[Read](https://github.com/PholosoBokaba/CTF-WRITEUPS/blob/PholosoBokaba-CTF-1/Host-Based%20Attacks.md) |
| 7 | Host-based Attacks CTF2| Linux /PrivEsc| Medium | SMB exploitation, credential cracking, privilege escalation|[Read](https://github.com/PholosoBokaba/CTF-WRITEUPS/blob/PholosoBokaba-CTF-1/Host-Based_CTF2.md) |
| 8 | Exploitation CTF1 |Network / Web| Medium |Metasploit modules, service exploitation, reverse shells | [Read](https://github.com/PholosoBokaba/CTF-WRITEUPS/blob/PholosoBokaba-CTF-1/Exploitation_CTF1.md) |
| 9 | Exploitation CTF2 |Network / Web | Medium| Public exploits (Exploit-DB), payload generation (msfvenom), shells	|[Read](https://github.com/PholosoBokaba/CTF-WRITEUPS/blob/PholosoBokaba-CTF-1/Exploitation_CTF2.md) |
| 10 | Exploitation CTF3|Network / Web | Medium | Manual exploitation, brute forcing, shell upgrade|[Read](https://github.com/PholosoBokaba/CTF-WRITEUPS/blob/PholosoBokaba-CTF-1/Exploitation%20CTF3.md) |
| 11 | Post-Exploitation CTF1|Windows  | Medium | Meterpreter, credential dumping, persistence |[Read](https://github.com/PholosoBokaba/CTF-WRITEUPS/blob/PholosoBokaba-CTF-1/Post-Exploitation%20CTF1.md)|
| 10 | Post-Exploitation CTF2| Linux | Medium | Pivoting/port forwarding, lateral movement, file transfer |[Read](https://github.com/PholosoBokaba/CTF-WRITEUPS/blob/PholosoBokaba-CTF-1/Post-Exploitation%20CTF2.md) |
| 11 | WebApp Pentesting | Web | Medium |Burp Suite, SQL injection (sqlmap), XSS, directory brute forcing |[Read](https://github.com/PholosoBokaba/CTF-WRITEUPS/blob/PholosoBokaba-CTF-1/WebApp%20Pentesting%20CTF1.md)|
| 12 | Metasploit Framework CTF1| Network /Web | Medium | Metasploit workflow, auxiliary scanners, workspaces/database	|[Read](https://github.com/PholosoBokaba/CTF-WRITEUPS/blob/PholosoBokaba-CTF-1/Metasploit%20Framework%20CTF1.md) |
| 13 | Metasploit Framework CTF2| Network /Web| Medium | Exploit modules, post modules, meterpreter sessions	 |[Read](https://github.com/PholosoBokaba/CTF-WRITEUPS/blob/PholosoBokaba-CTF-1/Metasploit%20Framework%20CTF2.md)|

## Repository Structure

```
.
CTF-WRITEUPS/
├── README.md                  ← index / landing page
├── 01-information-gathering/
│   └── CTF1.md
├── 02-footprinting-scanning/
│   └── CTF1.md
├── 03-enumeration/
│   └── CTF1.md
├── 04-vulnerability-assessment/
│   └── CTF1.md
├── 05-exploitation/
│   ├── CTF1.md
│   ├── CTF2.md
│   └── CTF3.md
├── 06-host-based-attacks/
│   ├── CTF1.md
│   └── CTF2.md
├── 07-network-based-attacks/
│   └── CTF1.md
├── 08-metasploit-framework/
│   ├── CTF1.md
│   └── CTF2.md
├── 09-post-exploitation/
│   ├── CTF1.md
│   └── CTF2.md
├── 10-webapp-pentesting/
│   └── CTF1.md
└── assets/                    ← screenshots, one subfolder per CTF
    └── exploitation-ctf1/
```

## Methodology

Every writeup follows the same workflow:

1. **Reconnaissance**: host discovery, port scanning, service and version detection
2. **Enumeration**: web directories, SMB shares, users, and service-specific checks
3. **Exploitation**: gaining initial access through the identified weakness
4. **Privilege Escalation**: moving from a low-privilege shell to full control
5. **Post-Exploitation**: looting, pivoting, and capturing flags

## Tools

| Category | Tools |
|----------|-------|
| Scanning | Nmap |
| Web | Burp Suite, Gobuster, ffuf |
| Exploitation | Metasploit |
| Environment | Kali Linux |
| Other |MsfVenom |
|       | Hydra  |
|       | Wireshark|
|       | Netcat|
|       |DavTest|
|       | smbclient|
## Skills Demonstrated

- Network scanning and service enumeration
- Web application testing
- Exploitation with Metasploit and manual techniques
- Privilege escalation on Windows and Linux
- Pivoting and lateral movement
- Clear technical documentation

## What Each Writeup Contains

- **Overview**: CTF name, target OS, difficulty, date completed
- **Objectives**: the flags or goals to achieve
- **Recon and Enumeration**: commands, output, and key findings
- **Exploitation**: the vulnerability, technique, and proof
- **Privilege Escalation**: how access was elevated
- **Flags**: redacted
- **Lessons Learned**: what was new, where I got stuck, what to revisit

## Disclaimer

All content here is for educational purposes only. Every test was performed in the authorized INE lab environment. Do not use these techniques against systems you do not own or have explicit written permission to test. Flags are redacted out of respect for the platform and other learners.

## Connect

- LinkedIn: www.linkedin.com/in/pholoso-seconds-6a554a300(#)
- GitHub: Pholoso Bokaba

---

