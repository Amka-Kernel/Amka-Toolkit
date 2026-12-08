# Amka-Toolkit

A powerful all-in-one penetration testing CLI built for Termux on Android.
Covers recon, web scanning, vulnerability testing, credential brute-force, exploit payloads, and reporting.
Single file. No local imports. Built for authorized security testing only.

---

## Legal Disclaimer

This tool is for authorized penetration testing only.
Only use it on systems you own or have explicit written permission to test.
The author is not responsible for any misuse.

---

## Requirements

- Android phone with Termux installed
- Python 3
- Internet connection

---

## Installation

Follow every step in order. Do not skip any step.

---

### Step 1 — Update Termux

Before installing anything, update your Termux packages.

pkg update && pkg upgrade -y

---

### Step 2 — Install system tools

These are the core tools the toolkit needs to work.

pkg install -y python git curl nmap whois dnsutils hydra nikto sqlmap netcat-openbsd ruby golang

---

### Step 3 — Install Python libraries

These are required for the toolkit interface and SSL scanning.

pip install rich sslyze arjun

---

### Step 4 — Install Ruby tools

WPScan is used for WordPress vulnerability scanning.

gem install wpscan

---

### Step 5 — Set up Go environment

Run these three commands to make Go tools available in Termux.

export PATH=$PATH:$HOME/go/bin

echo 'export PATH=$PATH:$HOME/go/bin' >> ~/.bashrc

source ~/.bashrc

---

### Step 6 — Install Go tools

Used for subdomain enumeration, fuzzing, and vulnerability scanning.

go install -v github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest

go install -v github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest

go install -v github.com/ffuf/ffuf/v2@latest

go install -v github.com/owasp-amass/amass/v4/...@master

---

### Step 7 — Install WhatWeb

WhatWeb identifies technologies used by a website.

git clone https://github.com/urbanadventurer/WhatWeb.git ~/WhatWeb

echo '#!/bin/bash' > $PREFIX/bin/whatweb

echo 'ruby ~/WhatWeb/whatweb "$@"' >> $PREFIX/bin/whatweb

chmod +x $PREFIX/bin/whatweb

gem install getoptlong

---

### Step 8 — Install Nikto Perl dependency

cpan XML::Writer


---

## Features

### 1. Recon
- Nmap quick, full, vuln, and script scans
- Whois lookup
- DNS lookup and zone transfer attempt
- Banner grab on top service ports
- OS detection
- Subdomain enumeration via subfinder and amass
- SMB enumeration
- SNMP enumeration
- FTP anonymous login check
- Traceroute

### 2. Web
- HTTP response headers
- HTTP methods probe
- Technology fingerprint via whatweb
- Directory fuzzing via ffuf
- Virtual host fuzzing via ffuf
- Nikto web scanner
- SSL/TLS audit via sslyze
- Parameter discovery via arjun
- WordPress scanner via wpscan
- Open redirect check
- CORS misconfiguration check
- Clickjacking check
- Security headers audit

### 3. Vulnerability Scan
- Nuclei medium, high, critical
- Nuclei full all severities
- SQLmap crawl and forms injection
- LFI and path traversal tester
- RFI tester
- Reflected XSS tester
- SSRF tester
- XXE injection tester
- SSTI tester
- Subdomain takeover check

### 4. Credentials
- Hydra brute-force SSH, FTP, Telnet, SMTP, RDP, POP3, IMAP, MySQL, MSSQL
- Hydra HTTP POST form brute-force

### 5. Exploit and Post
- 20+ reverse shells: bash, python, php, perl, ruby, lua, golang, powershell, msfvenom
- 6 web shells: PHP, ASP, ASPX, JSP
- Linux privilege escalation checklist
- Windows privilege escalation checklist

### 6. Network Utils
- Ping sweep /24 subnet
- Single port probe
- ARP scan

### 7. Reports
- Per-scan JSON and Markdown saved automatically
- Combined dark-theme HTML report per target

---

## Download and Run Amka-Toolkit

After completing all installation steps above, run these commands to get the tool.

Create the folder:

mkdir -p ~/Amka-Toolkit

Go into the folder:

cd ~/Amka-Toolkit

Clone the tool from GitHub:

git clone https://github.com/Amka-Kernel/Amka-Toolkit.git .

Run the tool:

python Amka-Toolkit.py

---

## Author

Amka-Kernel
https://github.com/Amka-Kernel
