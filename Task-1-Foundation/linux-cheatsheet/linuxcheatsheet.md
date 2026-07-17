# Linux Cheat Sheet

## File & Directory Commands

| Command | Description |
|---------|-------------|
| pwd | Show current directory |
| ls | List files and folders |
| cd | Change directory |
| mkdir | Create a directory |
| rmdir | Remove empty directory |
| touch | Create a file |
| cp | Copy files |
| mv | Move or rename files |
| rm | Delete files |

---

## File Permissions

| Command | Description |
|---------|-------------|
| chmod | Change permissions |
| chown | Change ownership |

Example:

chmod 755 file.txt
chmod 600 secret.txt

---

## User Commands

whoami
id
passwd

---

## Networking

ifconfig
ip addr
ping
netstat
traceroute

---

## Package Management

sudo apt update
sudo apt install <package>
sudo apt remove <package>
dpkg -l

---

## Cybersecurity Tools

### Nmap

nmap -sV <IP>

Purpose:
Discover open ports and services.

---

### Wireshark

Purpose:
Capture and analyze network packets.

---

### Netcat

nc -vz <IP> 21

Purpose:
Verify connectivity to specific ports.

---

### OpenSSL

openssl version
openssl rand -hex 16

Purpose:
Cryptography and secure random number generation.

---

### Burp Suite

Purpose:
Intercept and inspect HTTP/HTTPS web traffic.