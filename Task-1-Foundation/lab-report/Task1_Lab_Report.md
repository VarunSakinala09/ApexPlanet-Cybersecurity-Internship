# Task 1 - Foundation & Environment Setup

## Objective

The objective of this task was to set up a secure cybersecurity lab using VirtualBox, Kali Linux, and Metasploitable2, learn basic Linux commands, configure a Host-Only network, and explore essential cybersecurity tools.

---

## Environment

- Operating System (Host): Windows 11
- Virtualization Software: Oracle VirtualBox
- Attacker Machine: Kali Linux 2026.2
- Target Machine: Metasploitable2
- Network Mode: Host-Only Adapter

---

## Linux Commands Practiced

- pwd
- whoami
- ls
- cd
- mkdir
- touch
- chmod
- chown
- apt
- dpkg

---

## Networking Commands

- ifconfig
- ip addr
- ping
- netstat
- traceroute

---

## Practical Activities

### Host-Only Network

Configured a Host-Only Adapter to allow communication between Kali Linux and Metasploitable2 without exposing the vulnerable machine to the internet.

### Ping

Verified successful communication between:

- Kali: 192.168.56.102
- Metasploitable: 192.168.56.101

Result:
Successful communication with 0% packet loss.

### Nmap

Performed service detection scan.

Command:

nmap -sV 192.168.56.101

Observed multiple open ports such as FTP (21), SSH (22), HTTP (80), etc.

### Wireshark

Captured ICMP packets while pinging Metasploitable.

Observed:

- Echo Request
- Echo Reply

### Netcat

Verified open ports.

Commands:

nc -vz 192.168.56.101 21
nc -vz 192.168.56.101 80

Both ports responded successfully.

### OpenSSL

Verified OpenSSL installation and generated secure random hexadecimal data.

Commands:

openssl version
openssl rand -hex 16

### Burp Suite

Launched Burp Suite Community Edition.

Created a temporary project and accessed the dashboard successfully.

---

## Conclusion

Successfully created an isolated cybersecurity lab, configured networking, and practiced the usage of multiple security tools including Nmap, Wireshark, Netcat, OpenSSL, and Burp Suite.