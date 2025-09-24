# Nmap-Port-Scanning-Assignment1-
Internship Task 1 – Network Port Scanning using Nmap.  This repository documents the process of scanning a local network for open ports, analyzing services, identifying potential security risks, and answering interview questions related to basic network reconnaissance.

 Task 1: Scan Your Local Network for Open Ports

Objective:
Learn to discover open ports on devices in your local network to understand network exposure.
🛠 Tools Used
- **Nmap** (for scanning)
- **Wireshark** (optional, for packet capture & analysis)


##  Steps I Followed
1. Installed **Nmap** from the official website.  
2. Found local IP range (example: `192.168.1.0/24`).  
3. Ran the command:
→ This performs a **TCP SYN scan** across the local network.  
4. Nmap discovers live hosts and their open ports.  
5. Saved results as a `.txt` file.  
6. Optionally, analyzed traffic in **Wireshark**.  
7. Researched common services running on the detected ports.  
8. Identified potential risks from open ports.

##  Example Scan Output (Sample)
(Simulated, since actual scan requires running Nmap on a PC)

## Risks of Open Ports
- **Port 22 (SSH):** If weak passwords are used → brute force attacks possible.  
- **Port 80/443 (Web):** Could be vulnerable to web exploits if unpatched.  
- **Port 21 (FTP):** Often insecure; data transferred in plain text.  
- **SMB ports (139/445):** Exploitable for file sharing attacks (e.g., WannaCry ransomware).  

## 📂 Outcome
- Learned how port scanning exposes network services.  
- Understood how attackers use reconnaissance.  
- Gained awareness of network security basics.
- # Example Nmap Scan Output (Simulated)

Nmap scan report for 192.168.1.5
Host is up (0.012s latency).
Not shown: 997 closed ports
PORT    STATE SERVICE
22/tcp  open  ssh
80/tcp  open  http
443/tcp open  https

Nmap scan report for 192.168.1.10
Host is up (0.020s latency).
Not shown: 995 closed ports
PORT    STATE SERVICE
21/tcp  open  ftp
139/tcp open  netbios-ssn
445/tcp open  microsoft-ds

