# <p align="center"><img src="https://raw.githubusercontent.com/lucide-icons/lucide/main/icons/shield-alert.svg" width="40" height="40" /> Security Scanner Suite</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.8+-blue.svg?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Security-Tools-red.svg?style=for-the-badge&logo=google-cloud&logoColor=white" />
  <img src="https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge" />
</p>

---

A collection of professional-grade security scanning tools designed for network reconnaissance and web application vulnerability assessment.

## 🛠️ Included Tools

### [🛡️ Port Scanner](./port_scanner/)
<img src="https://raw.githubusercontent.com/lucide-icons/lucide/main/icons/network.svg" width="20" height="20" /> **Multi-threaded Network Scanner**
*   High-speed TCP port discovery using `ThreadPoolExecutor`.
*   Banner grabbing for service identification.
*   Customizable port ranges and timeouts.

### [🌐 Web Scanner](./web_scanner/)
<img src="https://raw.githubusercontent.com/lucide-icons/lucide/main/icons/globe.svg" width="20" height="20" /> **Vulnerability & Header Auditor**
*   Reflected XSS detection with advanced payloads.
*   Automated Security Header auditing (CSP, HSTS, etc.).
*   Detailed reporting of vulnerabilities and missing protections.

---

## 🚀 Getting Started

### Prerequisites
*   Python 3.8+
*   `requests` library (for Web Scanner)

```bash
pip install requests
```

### Installation
Clone the repository and navigate to the tool directory:
```bash
git clone https://github.com/yourusername/scanner-scripts.git
cd scanner-scripts
```

---

## ⚠️ Security Disclaimer
This toolkit is for **educational and ethical security testing only**. Unauthorized scanning of networks or web applications without explicit permission is illegal and unethical. The developers assume no liability for misuse of these tools.

---
<p align="center">Built with ❤️ for the Security Community</p>
