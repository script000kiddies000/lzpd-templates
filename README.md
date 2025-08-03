# Vulnerability Database

Repository berisi template vulnerability untuk LZPD (Lazy PenDoc) - tool penetration testing dan security assessment.

## 📋 Overview

Database ini berisi 35+ template vulnerability dalam format YAML yang dapat digunakan untuk:
- Standardisasi reporting vulnerability
- Integration dengan LZPD tool
- Reference untuk penetration testing
- Training dan education purposes

## 📁 Struktur Repository

```
vulnerability-database/
├── README.md                 # Dokumentasi utama
├── version.json             # File versioning
├── changelog.md             # Riwayat perubahan
├── contributors.md          # Daftar kontributor
├── .gitignore              # Repository management
├── vulnerability_database/  # Folder berisi file YAML vulnerability
│   ├── SQL_Injection.yaml
│   ├── Stored_Cross_Site_Scripting_(XSS).yaml
│   ├── Broken_Access_Control.yaml
│   ├── Insecure_Direct_Object_Reference_(IDOR).yaml
│   └── ... (31 file lainnya)
└── images/                  # Folder untuk gambar pendukung (opsional)
```

## 🚀 Cara Penggunaan

### 1. Sync dengan LZPD
1. Upload repository ini ke GitHub
2. Buka LZPD di `http://localhost:3001/vulnerabilities`
3. Input repository URL: `https://github.com/your-org/vulnerability-database`
4. Klik "Test Connection"
5. Jika berhasil, klik "Sync Now"

### 2. Manual Usage
- Setiap file YAML dapat digunakan sebagai template
- Copy dan customize sesuai kebutuhan assessment
- Follow format yang telah ditentukan

## 📊 Status Database

- **Total Vulnerabilities**: 35
- **Completed**: 35 (100% ✅)
- **Current Version**: 2025.01.15
- **Status**: Complete & Ready for Production

### Vulnerability Categories

#### 🔴 Critical Vulnerabilities (4)
✅ SQL Injection (CVSS 9.8)  
✅ Remote File Inclusion (CVSS 9.8)  
✅ PHP Code Injection (CVSS 9.8)  
✅ Unrestricted File Upload (CVSS 9.8)  

#### 🟠 High Vulnerabilities (7)
✅ Stored Cross-Site Scripting (XSS) (CVSS 6.1)  
✅ Broken Access Control (CVSS 8.6)  
✅ Insecure Direct Object Reference (IDOR) (CVSS 7.5)  
✅ Password Stored in Plaintext (CVSS 7.5)  
✅ phpMyAdmin Accessible (CVSS 8.6)  
✅ .env File Exposed (CVSS 7.5)  
✅ Unencrypted Connection (CVSS 7.5)  

#### 🟡 Medium Vulnerabilities (24)
✅ Reflected Cross-Site Scripting (XSS) (CVSS 5.4)  
✅ Open Redirect (CVSS 4.3)  
✅ Weak Password Policy (CVSS 5.4)  
✅ Login Page Password Guessing Attack (CVSS 5.3)  
✅ WordPress XMLRPC Enabled (CVSS 5.3)  
✅ Debug Mode Enabled (CVSS 3.1)  
✅ Directory Listing Enabled (CVSS 3.1)  
✅ Force HTTPS Not Implemented (CVSS 5.4)  
✅ TLS 1.0 Enabled (CVSS 5.4)  
✅ CORS Validation Failure (CVSS 5.4)  
✅ Clickjacking - X-Frame-Options Header Missing (CVSS 4.3)  
✅ Malware Detected in HTML File (CVSS 8.8)  
✅ Path Traversal via Misconfigured NGINX Alias (CVSS 7.5)  
✅ Sensitive File Exposed (CVSS 7.5)  
✅ Source Code Disclosure (CVSS 3.1)  
✅ SVN Repository Exposed (CVSS 3.1)  
✅ Application Error Messages Exposed (CVSS 3.1)  
✅ CGI Script Exposure (CVSS 3.1)  
✅ CodeIgniter Debug Mode Enabled (CVSS 3.1)  
✅ Git Configuration Exposed (CVSS 3.1)  
✅ No Plugin Security (Wordfence) (CVSS 5.3)  
✅ PHPinfo Pages Exposed (CVSS 3.1)  
✅ And 1 more...

## 📝 Format YAML

Setiap file YAML mengikuti format standar:

```yaml
title: "Vulnerability Name"
severity: "critical|high|medium|low"
cveId: "CVE-YYYY-XXXX"
cweId: "CWE-XXX"
affectedComponents: "Component description"
cvssVector: "CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H"
cvssScore: 9.8
description: |
  Detailed vulnerability description
impact: |
  Impact analysis
proofOfConcept: |
  Step-by-step exploitation guide
remediation: |
  Mitigation recommendations
references: |
  - OWASP references
  - Additional resources
tags: "relevant, tags"
metadata:
  author: "Security Team"
  created_date: "2025-01-15"
  source: "Vulnerability Database"
  version: "1.0"
```

## 🔧 Requirements

### Repository Requirements
- Repository harus **public** atau **private dengan akses**
- Branch default: `main` atau `master`
- File `version.json` wajib ada untuk sync
- Folder `vulnerability_database/` wajib ada untuk scan YAML

### YAML Requirements
- Format YAML valid
- Mengikuti template yang ditentukan
- Include proper CVSS scoring
- Provide actionable remediation steps

## 📈 Versioning

Menggunakan format tanggal `YYYY.MM.DD`:
- **2025.01.15** - Complete release (100% vulnerabilities filled)
- Update version setiap kali ada perubahan
- Track changes di `changelog.md`

## 🤝 Contributing

Lihat `contributors.md` untuk panduan kontribusi.

### Quick Start
1. Fork repository
2. Create feature branch
3. Add/improve vulnerability templates
4. Update version.json dan changelog.md
5. Submit pull request

## 📚 References

- [OWASP Top 10 2021](https://owasp.org/Top10/)
- [CWE/SANS Top 25](https://cwe.mitre.org/top25/)
- [CVSS Calculator](https://www.first.org/cvss/calculator/3.1)
- [LZPD Documentation](https://github.com/lzpd/docs)

## 📞 Support

Untuk pertanyaan atau dukungan:
- Create issue di repository
- Contact Security Team
- Check documentation di `changelog.md`

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

**Last Updated**: 2025-01-15  
**Version**: 2025.01.15  
**Status**: Complete ✅ (35/35 vulnerabilities)