# OIBSIP Security Analyst Internship

## Task 7 - Vulnerability Scanning with Nikto

### Objective

The objective of this task is to perform vulnerability scanning on a web server using Nikto and identify common security weaknesses and misconfigurations.

### Tools Used

* Nikto 2.5.0
* Parrot OS
* Terminal

### Target Information

Target Host: scanme.nmap.org

### Commands Used

```bash
nikto -Version
nikto -h scanme.nmap.org
nikto -h scanme.nmap.org -output nikto_scan_results.txt
```

### Procedure

1. Verified Nikto installation.
2. Selected the target host for scanning.
3. Performed vulnerability scanning using Nikto.
4. Saved scan results to a text file.
5. Collected screenshots for documentation.
6. Uploaded all files to GitHub.

### Findings

* Missing X-Frame-Options header.
* Missing X-Content-Type-Options header.
* Apache server information disclosure.
* Allowed HTTP methods detected.
* Additional security-related observations reported by Nikto.

### Files Included

* README.md
* nikto_scan_results.txt
* Screenshots Folder

### Conclusion

Nikto successfully scanned the target web server and identified several security-related findings and configuration issues. This task demonstrates the use of Nikto for basic vulnerability assessment and security analysis.

### DONE BY:-

Yesha Chauhan

Oasis Infobyte Security Analyst Internship
