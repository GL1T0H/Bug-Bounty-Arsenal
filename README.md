# 🛡️ Bug Bounty Arsenal

> A curated, structured collection of tools, resources, courses, and references for Bug Bounty Hunters and Penetration Testers.

[![Stars](https://img.shields.io/github/stars/yourusername/bug-bounty-arsenal?style=flat-square)](https://github.com/yourusername/bug-bounty-arsenal)
[![Last Updated](https://img.shields.io/badge/last%20updated-2025-blue?style=flat-square)]()
[![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)](LICENSE)

---

## 📌 Table of Contents

- [🎯 About](#-about)
- [🗺️ Roadmap](#️-roadmap)
- [🎥 Video Resources](#-video-resources)
- [⚔️ Tools](#️-tools)
  - [Recon & Enumeration](tools/recon/README.md)
  - [SQL Injection](tools/sqli/README.md)
  - [XSS Injection](tools/xss/README.md)
  - [XXE Injection](tools/xxe/README.md)
  - [SSRF](tools/ssrf/README.md)
- [📚 Courses](#-courses)
- [🔗 GitHub Resources](#-github-resources)
- [📥 Certifications & Downloads](#-certifications--downloads)
- [🤝 Contributing](#-contributing)

---

## 🎯 About

This repository is a structured knowledge base built for:

- 🐛 **Bug Bounty Hunters** — beginners and intermediates looking for a clear path
- 🔐 **Penetration Testers** — quick reference for tools and techniques
- 🎓 **Students** — learning web security, networking, and ethical hacking

Everything here is for **educational and ethical use only**. Always get proper authorization before testing.

---

## 🗺️ Roadmap

```
[1] Programming Basics → [2] Networking & Linux → [3] Web Fundamentals
        ↓                          ↓                        ↓
[4] Security Concepts → [5] Recon Techniques → [6] Exploitation
        ↓
[7] Bug Bounty Platforms (HackerOne / Bugcrowd)
```

See [docs/roadmap.md](docs/roadmap.md) for the full detailed roadmap.

---

## 🎥 Video Resources

### 📖 Programming & Basics

| Topic | Link | Language |
|-------|------|----------|
| What is Programming? | [Watch](https://www.youtube.com/watch?v=-5RfI6JvWvs) | Arabic |
| Algorithms (JavaScript) | [Playlist](https://www.youtube.com/playlist?list=PLS-MrzRLZtmevBUWhygZGbAmm83T4szTc) | Arabic |
| Data Structures | [Playlist](https://www.youtube.com/playlist?list=PL1DUmTEdeA6JlommmGP5wicYLxX5PVCQt) | Arabic |
| OOP (Python) | [Playlist](https://www.youtube.com/watch?v=fK2lLVqc8UY&list=PLuXY3ddo_8nzUrgCyaX_WEIJljx_We-c1) | Arabic |
| Python Course (Elzero) | [Playlist](https://www.youtube.com/watch?v=mvZHDpCHphk&list=PLDoPjvoNmBAyE_gei5d18qkfIe-Z8mocs) | Arabic |
| HTML (Elzero) | [Playlist](https://www.youtube.com/watch?v=6QAELgirvjs&list=PLDoPjvoNmBAw_t_XWUFbBX-c9MafPk9ji) | Arabic |
| CSS | [Watch](https://www.youtube.com/watch?v=Z-5QVutAEW4) | Arabic |
| HTML & CSS (One Video) | [Watch](https://www.youtube.com/watch?v=aHzw_8wWl48) | Arabic |
| JavaScript (Elzero) | [Playlist](https://www.youtube.com/watch?v=GM6dQBmc-Xg&list=PLDoPjvoNmBAx3kiplQR_oeDqLDBUDYwVv) | Arabic |
| PHP | [Playlist](https://www.youtube.com/watch?v=xcg9qq6SZ0w&list=PLDoPjvoNmBAy41u35AqJUrI-H83DObUDq) | Arabic |
| Node.js | [Playlist](https://www.youtube.com/watch?v=Bzzp0q0T5oM&list=PLQtNtS-WfRa8OF9juY3k6WUWayMfDKHK2) | Arabic |
| PHP vs Node.js | [Watch](https://www.youtube.com/watch?v=dtsJyxajGpI) | Arabic |
| Database Types | [Watch](https://www.youtube.com/watch?v=rQKJFlsifR8) | Arabic |
| SQL vs NoSQL | [Watch](https://www.youtube.com/watch?v=1Sb2wC7S5Rw) | Arabic |
| SQL Course | [Watch](https://www.youtube.com/watch?v=N-WPYk417yE) | Arabic |
| API Explained | [Watch](https://www.youtube.com/watch?v=dPNCFdoXdec) | Arabic |

### 🔍 Recon & Live Sessions

| Topic | Presenter | Link |
|-------|-----------|------|
| Privilege Escalation | TCM Security | [Watch](https://www.youtube.com/watch?v=ZTnwg3qCdVM) |
| Recon Methodology | GodfatherOrwa | [Watch](https://www.youtube.com/watch?v=XlmeSFm3RT4) |
| Live Recon | tomnomnom | [Watch](https://www.youtube.com/watch?v=nPK0x3jU4wQ) |
| Live Recon | hussein98d | [Watch](https://www.youtube.com/watch?v=x3cTsAUansA) |
| Live Recon | inhibitor181 | [Watch](https://www.youtube.com/watch?v=5OD6nUHR1l4) |
| Live Recon (amass + FFUF) | — | [Watch](https://www.youtube.com/watch?v=IbdEoocfEmE) |
| Live Recon on Rockstar | — | [Watch](https://www.youtube.com/watch?v=8Sqp_kryB4E) |
| Live Recon on Yahoo pt1 | nahamsec | [Watch](https://youtu.be/MIujSpuDtFY) |
| Live Recon on Yahoo pt2 | nahamsec | [Watch](https://www.youtube.com/watch?v=Iapvq-oOaK8) |
| Live Recon on Yahoo pt3 | nahamsec | [Watch](https://www.youtube.com/watch?v=4BtJic9TUCI) |
| Live Recon on Yahoo pt4 | nahamsec | [Watch](https://www.youtube.com/watch?v=_GWUxADsZnY) |
| 3 Must-Have Tools | nahamsec | [Watch](https://www.youtube.com/watch?v=4QdeBkLPy7o) |
| Favorite Tools Talk | nahamsec | [Watch](https://www.youtube.com/watch?v=3R2HkX-opeQ) |
| Wordlist Creation | — | [Watch](https://www.youtube.com/watch?v=QGbTaxtEQlg) |
| Nmap for Pentesters | — | [Watch](https://www.youtube.com/watch?v=wlqUO09J-nw) |
| Shodan | GodfatherOrwa | [Watch](https://youtu.be/WgMGLlpznao) |
| Shodan | — | [Watch](https://www.youtube.com/watch?v=Z2Lxx8l5FVY) |
| JSLUICE | — | [Watch](https://www.youtube.com/watch?v=BnQBp83YbqY) |
| Notify | — | [Watch](https://www.youtube.com/watch?v=wP3n1JnqtMU) |
| Nuclei | — | [Playlist](https://www.youtube.com/watch?v=k10mHT_BLzc&list=PL4du0U9bYcLZD7vygkOltT2KAreOjhBJj) |

---

## 📚 Courses

| Course | Instructor | Link |
|--------|------------|------|
| Beginner Start (Web Security) | Ebrahem Hegazy | [Watch](https://www.youtube.com/watch?v=BjfCWSFmIFI) |
| OSCP Preparation | nakerh | [Playlist](https://www.youtube.com/playlist?list=PL_yseowcuqYJc7wXtGIsshYp1B_W0M-ZK) |
| Penetration Testing | Hassan Saad | [Watch](https://www.youtube.com/watch?v=XaXZXDybqBQ) |
| CCNA | Mahmoud Elzoghbi | [Playlist](https://www.youtube.com/playlist?list=PLyDiLBk6tDH48IAmjAfH8OhrIeTSf23id) |
| CCNA | FREE4ARAB | [Playlist](https://www.youtube.com/playlist?list=PLLlr6jKKdyK2cNjQnBcSfGab2k9KNsUmg) |
| Linux System Administration | Arab Linux Community | [Playlist](https://www.youtube.com/playlist?list=PLy1Fx2HfcmWBpD_PI4AQpjeDK5-5q6TG7) |
| Red Hat Sysadmin I | MaharaTech | [Course](https://maharatech.gov.eg/course/view.php?id=2115) |
| Cisco CyberOps Associate | Dr. Ibrahim Gomaa | [Playlist](https://www.youtube.com/playlist?list=PLJLG3s28WJLDEzvtHOwlS6KlP8Um_Sq0y) |
| Security+ SY0-601 | netriders.academy | [Course](https://netriders.academy/courses/security/) |
| System Admin Crash Course 1 | Easy Networking | [Playlist](https://www.youtube.com/playlist?list=PLOih7EHMTWY6TRJWIugcZRyDgSif0ss9y) |
| System Admin Crash Course 2 | Easy Networking | [Playlist](https://www.youtube.com/playlist?list=PLOih7EHMTWY7XBW-y0bX_cZcVMFCPFLDb) |
| System Admin Crash Course 3 | Easy Networking | [Playlist](https://www.youtube.com/playlist?list=PLOih7EHMTWY5B9GvnKchPxKdPEHRbVMUo) |
| Intro to InfoSec | TheBestDefense | [Playlist](https://www.youtube.com/playlist?list=PL5LpARb4uOiow3_M-28_OWjmkdZrxSdnF) |
| SEC401 Security Essentials | Mo'men Mahmoud | [Playlist](https://www.youtube.com/playlist?list=PLw1qZU0g-670cpyFqY0LxS73_5JaHTsJ-) |

---

## 🔗 GitHub Resources

| Repository | Description |
|-----------|-------------|
| [Awesome Bugbounty Writeups](https://github.com/devanshbatham/Awesome-Bugbounty-Writeups) | Collection of bug bounty writeups |
| [TryHackMe Free Rooms](https://github.com/winterrdog/tryhackme-free-rooms) | List of free THM rooms |
| [Beginner Bug Bounty Resources](https://github.com/nahamsec/Resources-for-Beginner-Bug-Bounty-Hunters) | nahamsec's beginner guide |
| [Free APIs Collection](https://github.com/alfa155518/API-s-collection-free) | Free APIs for practice |
| [eJPT Prep](https://github.com/0xMat10/eJPT_Prep) | eJPT exam preparation |

---

## 📥 Certifications & Downloads

> ⚠️ These are course material archives. Download responsibly and only for study purposes.

| Certification | Link |
|--------------|------|
| eJPT | [Download](https://mega.nz/folder/PqYmlLCS#_eNx-yvFQ9jYoTJBEVPlcQ) |
| eCXD | [Download](https://mega.nz/folder/WmRAXJBQ#IW-8DyBF5d1r30qjjhBZIw) |
| eWPT | [Download](https://mega.nz/folder/unYEkQoJ#i5M55DKtFbay1eSVfIIFJw) |
| eMAPT | [Download](https://mega.nz/folder/nm4GDRhA#DfeoZP-rrrKYT0menK5oIg) |
| eCPPT | [Download](https://mega.nz/folder/juwSmDKS#QMPO65jB7DIvgMrWV2JzGA) |
| eWPTXv2 | [Download](https://mega.nz/folder/inBiEaII#MuwTWSqHHRkrnYWjXn9bgg) |
| eCPTXv2 | [Download](https://mega.nz/folder/qnpjEYbJ#GRxnfL612nmvnDFIPyRjfA) |

---

## 🤝 Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting a PR.

1. Fork the repository
2. Create your branch: `git checkout -b feature/add-resource`
3. Commit your changes: `git commit -m 'Add: new tool/resource'`
4. Push and open a Pull Request

---

## ⚠️ Disclaimer

This repository is for **educational purposes only**. The author is not responsible for any misuse. Always perform security testing with **explicit written permission**.

---

<p align="center">Made with ❤️ for the Arabic security community</p>
