# Dependency & Supply Chain Vulnerability Scanner 🛡️

![Python](https://img.shields.io/badge/Python-3.x-blue)
![OWASP](https://img.shields.io/badge/OWASP-A06%3A2021-red)
![Status](https://img.shields.io/badge/Status-Prototype-orange)

## What is this?

This is a security tool I built to tackle one of the most overlooked attack vectors in modern software: vulnerable dependencies. Every time you install a package with pip or npm, you're trusting someone else's code. But what if that code has security holes?

This scanner analyzes your project's dependency files (like `requirements.txt` for Python) and checks each package against Google's Open Source Vulnerability (OSV) database. It tells you exactly which packages have known security issues—things like remote code execution, SQL injection, or cross-site scripting vulnerabilities.

I created this after realizing how many projects I'd worked on had dependencies with publicly disclosed CVEs that nobody knew about. Supply chain attacks are becoming more common (remember the Log4Shell disaster?), and this tool helps catch those issues before they become problems.

## How it works

The scanner follows a simple but effective workflow:

1. **Parses your dependency file** - Reads `requirements.txt` and extracts package names with their exact versions
2. **Queries the OSV database** - Makes API calls to check each package against thousands of known vulnerabilities
3. **Reports findings** - Shows you which packages are vulnerable, what CVEs affect them, and how severe they are

The OSV database is maintained by Google and aggregates vulnerability data from multiple sources including GitHub Security Advisories, npm advisories, and Python's safety database. It's continuously updated, so you're checking against current threat intelligence.

## Why this matters

Supply chain vulnerabilities are now part of OWASP's Top 10 (A03:2025 - Vulnerable and Outdated Components). Here's why:

- **Transitive dependencies** - You might have secure code, but your dependencies have dependencies, creating a massive attack surface
- **Delayed patching** - Many developers don't update packages unless something breaks, leaving known vulnerabilities exploitable for months
- **Silent compromise** - Unlike your own code, you might never review what's in your dependencies
- **Real-world impact** - Major breaches like SolarWinds and Codecov started with compromised dependencies

This tool won't catch zero-days, but it will catch the low-hanging fruit that attackers love to exploit.

## Installation & Usage

First, install the only external dependency:

```bash
pip install requests
```

Clone the repository:

```bash
git clone https://github.com/orhunburakiyane/Dependency-Supply-Chain-Vulnerability-Scanner.git
cd Dependency-Supply-Chain-Vulnerability-Scanner
```

Run the scanner on your project:

```bash
python3 scanner.py requirements.txt
```

The scanner will output something like:

```
Checking Flask==2.0.1...
⚠️  VULNERABILITY FOUND: CVE-2023-30861
   Severity: HIGH
   Description: Flask vulnerable to disclosure of permanent session cookie
   
Checking requests==2.25.0...
✓ No known vulnerabilities

Scan complete: 2 packages checked, 1 vulnerability found
```

## Technical details

Built with Python 3 using:

- **requests** - For HTTP calls to the OSV API
- **json** - To parse API responses and dependency files
- Standard library modules for file I/O and parsing

The OSV API is free, requires no authentication, and returns structured JSON with vulnerability details including:

- CVE identifiers
- CVSS scores (severity ratings)
- Affected version ranges
- Links to security advisories
- Suggested patches or fixes


## Contributing

If you want to add features or fix bugs, pull requests are welcome. This is a learning project, so contributions that improve security coverage or add new package ecosystems would be especially valuable.

## Limitations

This tool checks for **known** vulnerabilities only. It won't:

- Detect zero-day vulnerabilities
- Analyze the actual code for security issues
- Check for malicious packages (typosquatting, backdoors)
- Verify package integrity or signatures

Use it as one layer of defense, not your only security measure.

## License

MIT License - use it in your projects, learn from it, improve it.

---

**Security tip:** Run this scanner regularly, especially before deploying to production. Set it up in your CI/CD pipeline so every commit gets checked automatically.
