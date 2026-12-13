<div align="center">

# ⚡ Office 365 Deployment & Activation Toolkit

**A clean, automated, and modular toolkit for deploying, configuring, verifying, and troubleshooting Microsoft Office 365 installations.**

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white)](#)
[![PowerShell](https://img.shields.io/badge/PowerShell-5.1%2B-5391FE?style=for-the-badge&logo=powershell&logoColor=white)](#)
[![Office 365](https://img.shields.io/badge/Microsoft-Office%20365-D83B01?style=for-the-badge&logo=microsoftoffice&logoColor=white)](#)
[![Status](https://img.shields.io/badge/Maintenance-Active-2EA44F?style=for-the-badge)](#)

---

[✨ Features](#-features) •
[📂 Structure](#-repository-structure) •
[⚙️ Prerequisites](#️-prerequisites) •
[🚀 Quick Start](#-quick-start) •
[🛠️ Troubleshooting](#️-troubleshooting) •
[⚠️ Disclaimer](#️-disclaimer)

</div>

<br>

## 📌 Overview

Managing **Microsoft Office 365** setups across fresh systems or test environments often involves repetitive configuration steps, residual license conflicts, and manual status checks. 

This repository provides a streamlined set of **PowerShell utilities, batch scripts, and XML configuration templates** to automate installation workflows, inspect activation states, and keep Office deployments organized.

<br>

## ✨ Features

| Feature | Description |
| :--- | :--- |
| ⚡ **Automated Deployment** | Pre-built Office Deployment Tool (ODT) XML templates for fast, customized installations. |
| 🔑 **Activation & License Check** | Instant inspection of installed product keys, subscription states, and volume activation status. |
| 🧩 **Modular App Selection** | Configure installations to include only the core apps you need (Word, Excel, PowerPoint, Outlook). |
| 🔄 **Update Channel Control** | Easily switch between Current, Monthly Enterprise, or Semi-Annual update channels. |
| 🧹 **Clean License Reset** | Safely clear cached credentials, conflicting keys, or leftover registry entries before re-activating. |
| 📋 **Diagnostic Logging** | Generates readable status outputs for quick debugging in lab or administrative environments. |

<br>

## 📂 Repository Structure

```text
📦 office-365-toolkit
 ┣ 📂 configs
 ┃ ┣ 📄 configuration-full.xml        # Full Office 365 ProPlus suite configuration
 ┃ ┗ 📄 configuration-lite.xml        # Lightweight install (Word, Excel, PowerPoint only)
 ┣ 📂 scripts
 ┃ ┣ 📜 install-office.ps1            # Automated ODT download & setup script
 ┃ ┣ 📜 check-status.ps1              # License & activation status diagnostic tool
 ┃ ┗ 📜 reset-license.cmd             # Cleans cached keys & resets licensing state
 ┣ 📂 docs
 ┃ ┗ 📄 troubleshooting.md            # Common error codes & resolution steps
 ┣ 📄 .gitignore
 ┗ 📄 README.md
