<div align="center">

# 🏥 MEDIZORA GENERAL HOSPITAL (CAPSTONE PROJECT)

**PENETRATION TESTING REPORT**
</div>

<p align="center">
  <img src="https://img.shields.io/badge/Skill-Cybersecurity-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Penetration%20Testing-C00000?style=flat-square&labelColor=000000&logo=kalilinux&logoColor=white" />
   <img src="https://img.shields.io/badge/Kali%20Linux-404040?style=flat-square&labelColor=C00000&logo=kalilinux&logoColor=white" />
  <img src="https://img.shields.io/badge/windows os-404040?style=flat-square&labelColor=C00000&logo=windows&logoColor=white" />
  <img src="https://img.shields.io/badge/NetworkWalks-404040?style=flat-square&labelColor=C00000" />  
  <img src="https://img.shields.io/badge/GitHub-404040?style=flat-square&labelColor=0070C0&logo=github&logoColor=white" />
  <div align="center">
<img src="https://img.shields.io/badge/👨🏽‍💻Pentester: Ukwueze%20Uchenna%20Collins-C00000?style=flat-square" />
</p>

---

<div align="center">
Week 4 Project | CYBERSECURITY |  NETWORKWALKS 
</p>
  
</div> 
<p align="left">
🚧 Project Details 
</p>

</div> 
<p align="left">
  
| **Field** | **Details** |
|---|---|
| **Pentester** | **Ukwueze Uchenna Collins** |
| **Program/Batch** | Networkwalks-B084 |
| **Date** | 27<sup>th</sup> November, 2026 |
| **Project Type** | Black-box Pentest |
| **Client Name** | Mediroza General Hospital |
| **Scope** | Full black-box penetration test. Identify vulnerabilities, exploit them to demonstrate real impact, and document all findings in a professional report |
| **Rules** | Testing limited to the target domain (https://medizorahospital.com) only. No social engineering. No denial of service. No testing outside agreed scope.|
|**Authorization** | Written authorization was provided by the client to conduct security testing on their web infrastructure. |

> ⚠️ **NOTE: This project is conducted in a controlled environment for educational purposes only. These techniques must never be applied to any system without explicit written permission from the owner.**

---

##  Project overview
This is a detailed penetration testing report of Medizora Hosptital web infrastructure covering four (4) phases/milestones:

**Milestone 1 (M1️⃣):** Involves attacking the website and finding three (3) confidential PDF lab reports of patients.

**Milestone 2 (M2️⃣):** Involves Cracking the encryption on all three (3) retrieved files from the Hospitals website.

**Milestone 3 (M3️⃣):** Involves Finding critical data exposure on the client server.

**Milestone 4 (M4️⃣):** A detailed Penetration Testing Report was written.

# 🎯 1. Liability Disclaimer

The activities documented in this report were conducted strictly on systems and devices for which prior written authorization was obtained, or on personally owned hardware. The contents of this document are intended strictly for educational and research purposes. The instructor, author, and Networkwalks assume no liability for the misuse or misapplication of this knowledge; all subsequent actions taken by the reader are their sole responsibility. Unauthorized system access constitutes a criminal offense in most jurisdictions, regardless of whether data or systems are damaged, and can result in severe legal penalties, significant fines, career impact (employment termination), and a permanent criminal record.

---

# ⚒️ 2. Tools Used and Purpose

| Tools Used | Purpose |
| --- | --- |
| cURL | Sending HTTP requests and reviewing web-server responses |
| Networkwalks Hash Calculator | Extracting PDF password hashes |
| Networkwalks Password Cracker | Testing PDF password hashes against wordlists |
| QPDF | Decrypting password-protected PDFs after password recovery in Kali |
| ExifTool | Reading hidden metadata from PDFs in Kali |
| Wget | Downloading files from the web server in the controlled test |
| ChatGPT | Converting raw SQL data into readable tables during analysis |

---
---

# 🔎 3. Findings

## Milestone 1 (M1) — Initial Access
---
### I. Username enumeration

Enumeration was performed to know if there is a pre-existing username and password on the patients login page. The patient login page returned different error messages for an unknown username and an incorrect password. Several passwords were inputted initially, along the line, ```admin``` was also inputted and it generated a different error message from the previously inputted usernames signifying that admin already existed.

- SQL injection login bypass:
  The ```warning sign``` below confirms that the username and password field is vulnerable and can be bypassed.

<img width="1920" height="1080" alt="Milestone1-3-homepage" src="https://github.com/user-attachments/assets/ac5029fe-9193-4a7b-9316-df021723f727" />

- After authentication bypass, three patient Pathology Reports were available to be downloaded (all password protected).

<img width="1920" height="1080" alt="milestone1-4-my lab report" src="https://github.com/user-attachments/assets/18e51550-ded9-49a0-b889-e027af210e94" />

<img width="1920" height="1080" alt="milestone1-5-patients report 1 2 3" src="https://github.com/user-attachments/assets/b167a4ba-d747-4762-b6d8-606ee339b7c0" />


### II. Reconnaissance 

Reconnaissance was performed against the https://medirozahospital.com domain using a Kali Linux tool: ```curl https://medirozahospital.com```.

HTTP headers leak the web server, caching stack and hidden endpoints. Attackers read headers to fingerprint the stack and find entry points 
without even loading the full page.

- HOW ATTACKERS USE THIS:

<img width="1920" height="1025" alt="Screenshot3 2026-11-27 212127" src="https://github.com/user-attachments/assets/5df4c70e-ac3b-46ea-afb5-17b05ee59977" />

**Further reconnaissance identified ```/old``` in ```robots.txt``` using ```curl https://medirozahospital.com/robots.txt```. This reveals those areas of the site that the hospital do not want the public eye or an attacker to see. That is, paths that were not visible through normal navigation on the website.**

These includes:

- ```/patient/```
  
- ```/staff/```
  
- ```/old/```

<img width="1920" height="1080" alt="Milestone1-2-curl" src="https://github.com/user-attachments/assets/29b847fc-f5e4-4da9-8edb-70aca4b38390" />

---





