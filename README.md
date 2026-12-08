# Amka-Toolkit

> A powerful all-in-one penetration testing CLI built for Termux (Android).  
> Covers recon, web scanning, vulnerability testing, credential brute-force, exploit payloads, and reporting.  
> Single-file. No local imports. Built for authorized security testing only.

---

## ⚠️ Legal Disclaimer

This tool is for **authorized penetration testing only**.  
Only use it on systems you own or have explicit written permission to test.  
The author is not responsible for any misuse.

---

## Requirements

- Android phone with [Termux](https://termux.dev) installed
- Python 3
- Internet connection for tool installation

---

## Installation

### Step 1 — Update Termux packages

```bash
pkg update && pkg upgrade -y

Step 2 — Install system tools

pkg install -y python git curl nmap whois dnsutils hydra nikto sqlmap netcat-openbsd ruby golang

Step 3 — Install Python tools

pip install rich sslyze arjun

Step 4 — Install Ruby tools

gem install wpscan

Step 5 — Install Go tools

export PATH=$PATH:$HOME/go/bin
echo 'export PATH=$PATH:$HOME/go/bin' >> ~/.bashrc
source ~/.bashrc

go install -v github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest
go install -v github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest
go install -v github.com/ffuf/ffuf/v2@latest
go install -v github.com/owasp-amass/amass/v4/...@master

Step 6 — Install whatweb

git clone https://github.com/urbanadventurer/WhatWeb.git ~/WhatWeb
echo '#!/bin/bash' > $PREFIX/bin/whatweb
echo 'ruby ~/WhatWeb/whatweb "$@"' >> $PREFIX/bin/whatweb
chmod +x $PREFIX/bin/whatweb
gem install getoptlong

Step 7 — Install nikto Perl dependency

cpan XML::Writer

Step 8 — Download Amka-Toolkit

mkdir -p ~/Amka-Toolkit
cd ~/Amka-Toolkit
git clone https://github.com/Amka-Kernel/Amka-Toolkit.git .

Step 9 — Run

python Amka-Toolkit.py

Tool Checklist

Tool
Install method
nmap
pkg install nmap
curl
pkg install curl
whois
pkg install whois
host
pkg install dnsutils
hydra
pkg install hydra
nikto
pkg install nikto
sqlmap
pkg install sqlmap
netcat
pkg install netcat-openbsd
ffuf
go install
nuclei
go install
subfinder
go install
amass
go install
whatweb
git clone + ruby
sslyze
pip install sslyze
arjun
pip install arjun
wpscan
gem install wpscan

Features

1. Recon

• Nmap quick, full, vuln, and default script scans
• Whois lookup
• DNS lookup and zone transfer attempt
• Banner grab on top service ports
• OS detection
• Subdomain enumeration via subfinder and amass
• SMB enumeration (shares, users, OS)
• SNMP enumeration
• FTP anonymous login check
• Traceroute

2. Web

• HTTP response headers
• HTTP methods probe (OPTIONS, PUT, DELETE, TRACE, PATCH)
• Technology fingerprint via whatweb
• Directory fuzzing via ffuf
• Virtual host fuzzing via ffuf
• Nikto web scanner
• SSL/TLS audit via sslyze
• Parameter discovery via arjun
• WordPress scanner via wpscan
• Open redirect check
• CORS misconfiguration check
• Clickjacking check
• Security headers audit

3. Vulnerability Scan

• Nuclei (medium, high, critical)
• Nuclei full (all severities)
• SQLmap crawl injection
• SQLmap forms injection
• LFI / path traversal tester
• RFI tester
• Reflected XSS tester
• SSRF tester
• XXE injection tester
• SSTI tester (Jinja2, Twig, EL, ERB)
• Subdomain takeover check

4. Credentials

• Hydra brute-force: SSH, FTP, Telnet, SMTP, RDP, POP3, IMAP, MySQL, MSSQL
• Hydra HTTP POST form brute-force

5. Exploit / Post

• Reverse shell payload generator (20+ shells: bash, python, php, perl, ruby, lua, golang, powershell, msfvenom)
• Web shell collection (PHP, ASP, ASPX, JSP)
• Linux privilege escalation checklist
• Windows privilege escalation checklist

6. Network Utils

• Ping sweep (/24 subnet)
• Single port probe
• ARP scan

7. Reports

• Per-scan JSON and Markdown saved automatically
• Combined dark-theme HTML report per target

Author

Amka-Kernel — github.com/Amka-Kernel
