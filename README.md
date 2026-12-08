# Amka-Toolkit

A powerful all-in-one penetration testing CLI built for Termux on Android.

> **Legal Disclaimer:** For authorized penetration testing only. Only use on systems you own or have written permission to test.

---

## Requirements

- Android with Termux
- Python 3
- Internet connection

---

## Installation

### Step 1 - Update Termux

Before installing anything, update your Termux packages.

```bash
pkg update && pkg upgrade -y
```

### Step 2 - Install system tools

These are the core tools the toolkit needs.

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

Run these two commands to make Go tools available.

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

### Step 8 - Install Nikto dependency

```bash
cpan XML::Writer
```

---

## Features

**Recon** - Nmap scans, Whois, DNS, banner grab, OS detection, subfinder, amass, SMB, SNMP, FTP, traceroute

**Web** - Headers, HTTP methods, WhatWeb, ffuf, Nikto, sslyze, arjun, WPScan, CORS, clickjacking, security headers

**Vulnerability Scan** - Nuclei, SQLmap, LFI, RFI, XSS, SSRF, XXE, SSTI, subdomain takeover

**Credentials** - Hydra brute-force SSH, FTP, Telnet, SMTP, RDP, POP3, IMAP, MySQL, MSSQL, HTTP POST

**Exploit and Post** - 20+ reverse shells, 6 web shells, Linux and Windows privesc checklists

**Network Utils** - Ping sweep, port probe, ARP scan

**Reports** - Auto JSON and Markdown per scan, combined dark-theme HTML report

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
