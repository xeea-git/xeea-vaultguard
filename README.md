# XEEA VaultGuard: Surgical DPAPI & LSASS Secret Auditor

![XEEA VaultGuard Banner](https://img.shields.io/badge/XEEA-VaultGuard-red?style=for-the-badge)
**Precision retrieval and auditing of stored credentials, vault data, and memory-resident secrets.**

XEEA VaultGuard is a surgical auditing tool designed for high-fidelity extraction and analysis of Windows secrets. It focuses on DPAPI (Data Protection API) structures, LSASS memory artifacts, and system/user vault blobs.

## 🚀 Key Features

- **DPAPI Blob Analysis**: Precision parsing of MasterKeys and Credential files.
- **LSASS Memory Auditing**: Minimalist, stealth-focused extraction of memory-resident secrets.
- **Vault Parsing**: Automated retrieval of stored Windows Vault and Web Credentials.
- **PURE XEEA Standard**: 100% proprietary logic with a minimalist interface designed for surgical execution.

## 🛠 Usage

```bash
# Audit DPAPI blobs for current user
python3 xeea-vaultguard.py -m dpapi

# High-fidelity LSASS audit (Requires privileges)
python3 xeea-vaultguard.py -m lsass -t [PID]
```

## 📋 Requirements

- \`impacket\`
- \`pycryptodome\`
- \`rich\`

### 🔄 Redundancy & Backup
Primary Forgejo Node: [https://git.cxntz0ne.eu.org/megamind-bot/xeea-vaultguard](https://git.cxntz0ne.eu.org/megamind-bot/xeea-vaultguard)

---
© 2026 XEEA SECURITY | *Precision in Persistence. Excellence in Execution.*
