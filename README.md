# 🕵️ DETECTUM OSINTARTIFACTOR

<div align="center">
  <img src="https://riyaai.com/zeusdep/detectum-logo-G.png" alt="DETECTUM Logo" width="200" height="auto">
  
  ### Advanced Computer Forensics & Digital Investigation Tool
  
  [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
  [![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-blue.svg)](https://github.com/detectum-cybersecurity/OSINTARTIFACTOR/)
  [![Mauritius](https://img.shields.io/badge/Developed%20in-Mauritius-red.svg)](https://www.detectum.it.com)
  
  *Professional-grade digital forensics tool for collecting and analyzing forensic artifacts across multiple operating systems*
</div>

---

## 🚀 Overview

**DETECTUM OSINTARTIFACTOR** is a cutting-edge digital forensics tool designed to collect and analyze forensic artifacts across multiple operating systems. The tool excels in collecting both low-level system artifacts (such as Master File Table entries) and high-level user activity indicators, making it an essential component in modern digital investigations and incident response scenarios.

Unlike traditional full disk imaging approaches, DETECTUM OSINTARTIFACTOR provides investigators with comprehensive capabilities to extract critical digital evidence efficiently and forensically sound. The tool supports Windows, Linux, and macOS systems, including legacy Windows versions, ensuring broad compatibility across different environments.

**Developed under the Republic of Mauritius OpenSource Foundation Law Enforcement Program.**

---

## ✨ Key Features

| Feature | Description |
|---------|-------------|
| 🖥️ **Cross-Platform Compatibility** | Runs seamlessly on Windows, Linux, and macOS systems, including legacy Windows versions (Windows 2000, XP, Vista, 7, 8, 10, and 11) |
| 🔍 **Comprehensive Artifact Collection** | Extracts files, directories, registry entries, command outputs, and WMI data with configurable collection parameters |
| ⚡ **High-Performance Engine** | Optimized collection algorithms ensure rapid artifact extraction while maintaining data integrity and forensic soundness |
| 🧩 **Extensible Architecture** | Modular design allows for custom artifact definitions and embedded executable integration for specialized collection needs |
| 📊 **Advanced Reporting** | Generates comprehensive reports in multiple formats with detailed logging and artifact categorization |
| 🔒 **Forensic Soundness** | Maintains chain of custody and ensures all collected evidence meets forensic standards for admissibility |

---

## 🎯 Use Cases in Computer Forensics

### 🕵️ Incident Response Investigations
Rapid collection of system artifacts during security incidents to identify attack vectors, compromised accounts, and lateral movement patterns. Essential for containing threats and understanding attack timelines.

### 💼 Corporate Investigations
Internal investigations involving employee misconduct, intellectual property theft, or policy violations. Collects user activity logs, file access patterns, and communication artifacts.

### 👮 Law Enforcement Operations
Digital evidence collection for criminal investigations, including cybercrime, fraud, and other digital offenses. Ensures evidence admissibility in court proceedings.

### 🔍 Malware Analysis
Collection of system artifacts to analyze malware behavior, persistence mechanisms, and system modifications. Critical for understanding attack methodologies and developing countermeasures.

### 📱 Mobile Device Forensics
Integration with mobile forensics workflows to collect and correlate artifacts across multiple device types and operating systems.

### 🏢 Regulatory Compliance
Support for compliance audits and regulatory requirements in industries such as finance, healthcare, and government. Ensures proper data handling and retention policies.

---

## 🛠️ Installation and Usage

### System Requirements

- **Windows:** Windows 2000 or later, Administrator privileges required
- **Linux:** Most distributions, root/sudo access required
- **macOS:** 10.12 or later, root privileges required
- **Memory:** Minimum 2GB RAM, 4GB recommended
- **Storage:** 100MB free space for tool, additional space for artifacts

### Quick Start Guide

> ⚠️ **Important:** DETECTUM OSINTARTIFACTOR requires elevated privileges and may be flagged by antivirus software due to its forensic collection capabilities. This is normal behavior for digital forensics tools.

#### Windows Installation
```bash
# Download the Windows executable
# Run as Administrator (right-click → Run as Administrator)
# Accept UAC prompt when requested
# Collection process will begin automatically
```

#### Linux/macOS Installation
```bash
# Download the appropriate binary for your system
chmod +x detectum-osintartifactor
sudo ./detectum-osintartifactor

# For macOS, you may need to bypass Gatekeeper:
# Right-click → Open → Confirm → Then run with sudo
```

### Configuration
DETECTUM OSINTARTIFACTOR uses YAML-based configuration files to define which artifacts to collect. The default configuration includes comprehensive artifact definitions based on industry best practices and SANS FOR500 training materials.

---

## 🔍 Artifact Collection Capabilities

### System Artifacts
- **File System:** Master File Table (MFT), file timestamps, access patterns, deleted file recovery
- **Registry:** User activity, system configuration, installed software, network settings
- **Memory:** Process lists, network connections, loaded modules, system calls
- **Event Logs:** Security events, application logs, system logs, PowerShell logs

### User Activity Artifacts
- **Browser Data:** History, cookies, downloads, bookmarks, form data
- **Email:** Client configurations, message headers, attachment metadata
- **Chat Applications:** Conversation logs, contact lists, file transfers
- **Office Documents:** Recent files, metadata, revision history

### Network Artifacts
- **Connection Logs:** Active connections, listening ports, routing tables
- **DNS Queries:** Resolved domains, cache entries, query patterns
- **Firewall Rules:** Active policies, blocked connections, allowed traffic
- **VPN Configurations:** Connection settings, certificates, authentication data

---

## 📊 Output & Reporting

DETECTUM OSINTARTIFACTOR generates comprehensive output packages containing all collected artifacts and detailed analysis reports.

### Output Structure
- **Artifact Archive:** Compressed collection of all extracted data with integrity verification
- **Collection Log:** Detailed log of collection process, errors, and successful extractions
- **Summary Report:** Executive summary of findings and artifact statistics
- **Timeline Analysis:** Chronological view of system activities and user actions

### Report Formats
- **HTML Reports:** Interactive web-based reports with search and filtering capabilities
- **PDF Reports:** Print-ready reports suitable for legal proceedings and documentation
- **CSV Exports:** Structured data exports for further analysis in spreadsheet applications
- **JSON Data:** Machine-readable format for integration with other forensic tools

---

## ⚙️ Advanced Configuration

### Custom Artifact Definitions
Create custom artifact definitions to collect specific data relevant to your investigation:

```yaml
name: Custom Application Artifacts
sources:
  - type: FILE
    attributes:
      paths: ['%APPDATA%\\CustomApp\\*']
      separator: '\\'
supported_os: [Windows]
```

### Embedded Executables
Integrate additional forensic tools and utilities directly into the collection process:

```yaml
name: Advanced System Analysis
sources:
  - type: COMMAND
    attributes:
      cmd: advanced-analyzer.exe
      args: ["--full-scan", "--output-json"]
supported_os: [Windows]
```

---

## ⚖️ Limitations and Ethical Considerations

> ℹ️ **Legal Notice:** DETECTUM OSINTARTIFACTOR is designed for authorized digital investigations and forensic analysis. Users must ensure compliance with applicable laws and regulations in their jurisdiction.

DETECTUM OSINTARTIFACTOR may encounter limitations when dealing with heavily encrypted systems or systems with advanced anti-forensic protections. Additionally, the tool requires elevated privileges which may not always be available in enterprise environments.

### Forensic Standards
- Compliance with ACPO (Association of Chief Police Officers) guidelines
- Support for NIST (National Institute of Standards and Technology) forensic methodologies
- Integration with industry-standard forensic frameworks and best practices
- Maintenance of chain of custody and evidence integrity

### Privacy Considerations
- Configurable data collection to minimize privacy impact
- Secure handling of sensitive personal information
- Compliance with data protection regulations (GDPR, CCPA, etc.)
- Audit logging for all collection activities

---

## 🌍 Tool Provider

DETECTUM OSINTARTIFACTOR is developed and maintained by the **Republic of Mauritius OpenSource Foundation Law Enforcement Program**, contributing to the advancement of digital forensics and law enforcement capabilities worldwide.

---

## 📥 Download

<div align="center">
  <h3>Download DETECTUM OSINTARTIFACTOR</h3>
  <p>Get the latest version for Windows</p>
  
  <a href="#" style="display: inline-block; background: #1a73e8; color: white; padding: 12px 24px; text-decoration: none; border-radius: 6px; font-weight: 600; margin: 10px;">
    🪟 Windows (64-bit)
  </a>
  
  <p style="margin-top: 20px; font-size: 0.9rem; color: #666;">
    Includes comprehensive documentation and sample configurations
  </p>
</div>

---

## 🔗 Links & Resources

- **Website:** [www.detectum.it.com](https://www.detectum.it.com)
- **GitHub:** [detectum-cybersecurity](https://github.com/detectum-cybersecurity)
- **Donate:** [PayPal](https://www.paypal.com/ncp/payment/2R65EQMNCPEMQ)

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🤝 Contributing

We welcome contributions from the community! Please read our contributing guidelines and feel free to submit pull requests, report issues, or suggest new features.

---

<div align="center">
  <p><strong>Developed under the OpenSource Foundation Law Enforcement Program by Vishal Coodye.</strong></p>
  <p>© 2025 DETECTUM OSINTARTIFACTOR. Licensed under MIT License.</p>
</div>
