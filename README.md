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
