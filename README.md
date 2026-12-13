```markdown
<div align="center">

# 🚀 Office 365 Deployment & Activation Toolkit

**A clean, automated, and reliable utility suite for managing Microsoft Office 365 installations, configurations, and licensing workflows.**

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white)](#)
[![Office](https://img.shields.io/badge/Suite-Microsoft%20365%20%2F%20Office%20365-D83B01?style=for-the-badge&logo=microsoftoffice&logoColor=white)](#)
[![Maintained By](https://img.shields.io/badge/Organization-All%20Safe%20International-107C41?style=for-the-badge)](#)
[![Author](https://img.shields.io/badge/Author-Aayush%20Jagtap-24292F?style=for-the-badge&logo=github&logoColor=white)](#)

---

[✨ Features](#-key-features) • [📂 Structure](#-repository-structure) • [⚡ Quick Start](#-quick-start-guide) • [🛠️ Commands](#️-useful-diagnostic-commands) • [🛡️ Disclaimer](#️-disclaimer)

</div>

<br>

## 📖 Overview

The **Office 365 Deployment & Activation Toolkit** provides a streamlined set of scripts, Office Deployment Tool (ODT) XML templates, and license management utilities. Built for efficiency, clarity, and ease of use, this repository helps system administrators, IT professionals, and lab environments deploy, verify, and troubleshoot **Microsoft Office 365** setups without unnecessary bloat.

<br>

---

## ✨ Key Features

* ⚡ **Rapid Automated Deployment** — Pre-configured XML templates to install only the exact Office applications you need (Word, Excel, PowerShell, Outlook, etc.).
* 🔑 **License & Activation Management** — Inspect installed product keys, verify subscription states, and manage volume or KMS activation statuses cleanly.
* 🔄 **Update Channel Switching** — Easily switch between Current Channel, Monthly Enterprise Channel, and Semi-Annual Enterprise Channel.
* 🧹 **Clean Reset & Troubleshooting** — Clear conflicting or expired license tokens and repair broken Office installations before a fresh setup.
* 📋 **Lightweight & Transparent** — Human-readable scripts and clear documentation with zero hidden background dependencies.

<br>

---

## 📂 Repository Structure

```text
📁 Office-365-Toolkit/
 │
 ├── 📂 configs/
 │    ├── ⚙️ configuration-64bit.xml      # Standard 64-bit Office 365 deployment config
 │    └── ⚙️ configuration-minimal.xml    # Lightweight Word, Excel & PowerPoint setup
 │
 ├── 📂 scripts/
 │    ├── 📜 deploy-office.ps1            # Automated ODT installation script
 │    ├── 📜 check-activation.bat         # Quick license & activation status checker
 │    └── 📜 reset-licenses.bat           # Clean residual Office license keys
 │
 ├── 📂 docs/
 │    └── 📘 troubleshooting-guide.md     # Common error codes & resolution steps
 │
 └── 📖 README.md                         # Project documentation

```

---

## 💻 System Requirements

| Requirement | Specification |
| --- | --- |
| 🖥️ **Operating System** | Windows 10 (version 1903 or later) / Windows 11 |
| 🏗️ **Architecture** | 64-bit (x64) recommended / 32-bit (x86) supported |
| 🔐 **Permissions** | Local Administrator privileges required |
| 🌐 **Connectivity** | Active Internet connection for ODT package retrieval & online verification |

---

## ⚡ Quick Start Guide

### 1️⃣ Clone the Repository

Open **PowerShell** or **Command Prompt** and clone this repository to your local machine:

```bash
git clone [https://github.com/your-username/your-repo-name.git](https://github.com/your-username/your-repo-name.git)
cd your-repo-name

```

### 2️⃣ Review Your Configuration

Open the `configs/` directory and verify that the `.xml` file matches your preferred architecture (`64` or `32`), language (`en-us`), and desired Office applications.

### 3️⃣ Run as Administrator

Right-click your chosen script inside the `scripts/` folder and select **Run as Administrator**, or execute via an elevated terminal:

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force
.\scripts\deploy-office.ps1

```

> 💡 **Tip:** Always close any open Microsoft Office applications before running deployment, channel-switching, or license-reset scripts.

---

## 🛠️ Useful Diagnostic Commands

You can manually inspect or manage your Office 365 licensing status from an **Elevated Command Prompt (Admin)** using the built-in `ospp.vbs` script:

* 🔍 **Check Current License & Activation Status:**
```cmd
cscript "%ProgramFiles%\Microsoft Office\Office16\OSPP.VBS" /dstatus

```


* 🗑️ **Remove an Existing Partial Product Key (Replace `XXXXX` with last 5 characters):**
```cmd
cscript "%ProgramFiles%\Microsoft Office\Office16\OSPP.VBS" /unpkey:XXXXX

```


* 🔄 **Trigger Online Activation Check:**
```cmd
cscript "%ProgramFiles%\Microsoft Office\Office16\OSPP.VBS" /act

```



---

## 🤝 Contributing

Contributions, improvements, and documentation updates are always welcome!

1. 🍴 **Fork** the repository.
2. 🌿 **Create** a new feature branch (`git checkout -b feature/your-improvement`).
3. 💾 **Commit** your changes (`git commit -m "Add clean configuration template"`).
4. 🚀 **Push** to your branch (`git push origin feature/your-improvement`).
5. 📬 **Open** a Pull Request.

---

## 🛡️ Disclaimer

> ⚠️ **Important Notice:** This repository and its contents are provided strictly for **educational purposes, isolated lab testing, and legitimate enterprise/volume license administration**. Neither **All Safe International** nor **Aayush Jagtap** endorses software piracy or unauthorized circumvention of licensing protections. Users are solely responsible for ensuring compliance with Microsoft's End User License Agreements (EULA) and applicable local regulations.

---

### 🏢 Maintained by **All Safe International**

**Developed & Curated by Aayush Jagtap**

⭐ *If you found this repository helpful, consider giving it a star!* ⭐
