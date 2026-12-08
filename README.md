# Amka-Toolkit

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python)
![Platform](https://img.shields.io/badge/Platform-Termux%20%7C%20Android-green?style=for-the-badge&logo=android)
![License](https://img.shields.io/badge/License-MIT-red?style=for-the-badge)
![Version](https://img.shields.io/badge/Version-3.0-orange?style=for-the-badge)

> A powerful all-in-one penetration testing CLI built for Termux on Android.
> Single file. No local imports. Built for authorized security testing only.

---

## Legal Disclaimer

> This tool is for **authorized penetration testing only**.
> Only use it on systems you own or have explicit written permission to test.
> The author is not responsible for any misuse.

---

## Requirements

- Android phone with Termux installed
- Python 3
- Internet connection

---

## Installation

Follow every step in order. Do not skip any step.

### Step 1 - Update Termux

Before installing anything, update your Termux packages.

```bash
pkg update && pkg upgrade -y
```

### Step 2 - Install system tools

These are the core tools the toolkit needs to work.

```bash
pkg install -y python git curl nmap whois dnsutils hydra nikto sqlmap netcat-openbsd ruby golang
```

### Step 3 - Install Python libraries

Required for the toolkit interface and SSL scanning.

```bash
pip install rich sslyze arjun
```

### Step 4 - Install Ruby tools

WPScan is used for WordPress vulnerability scanning.

```bash
gem install wpscan
```

### Step 5 - Set up Go environment

Run these commands to make Go tools available in Termux.

```bash
export PATH=$PATH:$HOME/go/bin
```

```bash
echo 'export PATH=$PATH:$HOME/go/bin' >> ~/.bashrc && source ~/.bashrc
```

### Step 6 - Install Go tools

Used for subdomain enumeration, fuzzing, and vulnerability scanning.

```bash
go install -v github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest
```

```bash
go install -v github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest
```

```bash
go install -v github.com/ffuf/ffuf/v2@latest
```

```bash
go install -v github.com/owasp-amass/amass/v4/...@master
```

### Step 7 - Install WhatWeb

WhatWeb identifies technologies used by a website.

```bash
git clone https://github.com/urbanadventurer/WhatWeb.git ~/WhatWeb
```

```bash
echo '#!/bin/bash' > $PREFIX/bin/whatweb && echo 'ruby ~/WhatWeb/whatweb "$@"' >> $PREFIX/bin/whatweb && chmod +x $PREFIX/bin/whatweb
```

```bash
gem install getoptlong
```

### Step 8 - Install Nikto Perl dependency

```bash
cpan XML::Writer
```

---

## Features

### Recon
- Nmap quick, full, vuln, and script scans
- Whois lookup
- DNS lookup and zone transfer
- Banner grab
- OS detection
- Subfinder and amass
- SMB, SNMP, FTP enumeration
- Traceroute

### Web
- HTTP headers and methods
- WhatWeb fingerprint
- Directory and vhost fuzzing via ffuf
- Nikto, sslyze, arjun, WPScan
- Open redirect, CORS, clickjacking, security headers

### Vulnerability Scan
- Nuclei medium, high, critical, full
- SQLmap, LFI, RFI, XSS, SSRF, XXE, SSTI
- Subdomain takeover

### Credentials
- Hydra brute-force SSH, FTP, Telnet, SMTP, RDP, POP3, IMAP, MySQL, MSSQL
- Hydra HTTP POST form

### Exploit and Post
- 20+ reverse shells: bash, python, php, perl, ruby, lua, golang, powershell
- 6 web shells: PHP, ASP, ASPX, JSP
- Linux and Windows privesc checklists

### Network Utils
- Ping sweep /24
- Single port probe
- ARP scan

### Reports
- Per-scan JSON and Markdown saved automatically
- Combined dark-theme HTML report per target

---

## Download Amka-Toolkit

```bash
git clone https://github.com/Amka-Kernel/Amka-Toolkit.git
```

```bash
cd Amka-Toolkit
```

```bash
python Amka-Toolkit.py
```

---

## Author

**Amka-Kernel** - [github.com/Amka-Kernel](https://github.com/Amka-Kernel)

---

<p align="center">Made with love for the security community</p>
