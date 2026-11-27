<div align="center">

# 🏥 MEDIROZA GENERAL HOSPITAL (CAPSTONE PROJECT)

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
| **Rules** | Testing limited to the target domain (https://medirozahospital.com) only. No social engineering. No denial of service. No testing outside agreed scope.|
|**Authorization** | Written authorization was provided by the client to conduct security testing on their web infrastructure. |

> ⚠️ **NOTE: This project is conducted in a controlled environment for educational purposes only. These techniques must never be applied to any system without explicit written permission from the owner.**

---

##  Project overview
This is a detailed penetration testing report of Medizora Hosptital web infrastructure covering four (4) distinct phases:

**Phase 1️⃣:** Involves attacking the website and finding three (3) confidential PDF lab reports of patients.

**Phase 2️⃣:** Involves Cracking the encryption on all three (3) retrieved files from the Hospitals website.

**Phase 3️⃣:** Involves Finding critical data exposure on the client server.

**Phase 4️⃣:** A detailed Penetration Testing Report was written.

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

## 3.1 Phase 1 — Accessing The Hospital Site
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

<img width="1920" height="1080" alt="medizora sql" src="https://github.com/user-attachments/assets/45d1470a-12f1-4152-a1ea-2e4b00f4c23d" />

---

## 3.2 Phase 2 — Cracking the pdf Encrypted patient files

---

### I. Networkwalks hash calculator and password cracker:

To access the patients reports in the three folders downloaded, I used the Networkwalks password cracker and hash calculator provided by my instructor

- **Results for Patients Pathology Report 1 as seen below**
  
<img width="1920" height="1080" alt="milestone2-pdf report 1 hash1" src="https://github.com/user-attachments/assets/2ca6a419-603f-4012-9fca-8455c42e6c5c" />

<img width="1920" height="1077" alt="milestone2-pdf report1-cracked" src="https://github.com/user-attachments/assets/4f653a30-fb9b-41ff-a9f9-21faf50cc5fa" />

<img width="1920" height="1080" alt="milestone2-pdf report 1-patients records" src="https://github.com/user-attachments/assets/ef799c86-99c2-4885-a3a1-744fd491796d" />

---

- **Results for Patients Pathology Report 2 as seen below**

<img width="1915" height="1080" alt="milestone2-pdf report 2 hash" src="https://github.com/user-attachments/assets/f154bc7b-0878-4792-b2bd-1738e0e33bfa" />

<img width="1920" height="1080" alt="milestone2-pdf report 2-cracked" src="https://github.com/user-attachments/assets/1d3aa9fa-574d-48c9-a1d0-e0a980cfc19e" />

<img width="1920" height="1080" alt="milestone2-pdf 2-patients records" src="https://github.com/user-attachments/assets/d756ab58-016d-45ef-b2ef-bb61002397dd" />

---

- **Results for Patients Pathology Report 3 as seen below**

<img width="1920" height="1080" alt="milestone 2-pdf report 2 hash" src="https://github.com/user-attachments/assets/10732e79-8bb5-4974-96d2-4e13116ebd5b" />

Access to file was denied as further wordlist was needed

<img width="1920" height="1080" alt="milestone 2-pdf report 2 hash error" src="https://github.com/user-attachments/assets/92e7dc40-a02e-4bc2-9f6c-a615aa78406e" />

A wordlist called ```JTR``` containing more passwords was downloaded and uploaded to the Networkwalks password cracker

<img width="1920" height="1080" alt="milestone 2-pdf report-jtr txt" src="https://github.com/user-attachments/assets/113bda81-0ea9-41ac-b53c-dbff1ae10b92" />

<img width="1920" height="1080" alt="password cracked" src="https://github.com/user-attachments/assets/281a3061-55ea-4a03-957f-2fb81dd2699c" />

<img width="1920" height="1080" alt="pdf report3" src="https://github.com/user-attachments/assets/da6e1023-ca87-4818-b858-a5a8fb8a9688" />

---
---

## 3.2 Phase 3 — Finding critical data exposure on the client server.

- ```Qpdf``` for decrypting password-protected PDF files after cracking 

- ```Exiftool``` for reading hidden metadata from PDF files 

<img width="1920" height="1080" alt="report3" src="https://github.com/user-attachments/assets/53be9451-6de4-49db-b7ba-bede09a92a3b" />

---

## 3.2 Phase 4 — Finding critical data exposure on the client server.

Report is attached below

[MEDIZORA GENERAL HOSPITAL.pdf](https://github.com/user-attachments/files/35533471/MEDIZORA.GENERAL.HOSPITAL.pdf)

---
---


## 📌 Project Information

| **Project Details** | **Information** |
|---|---|
| 1️⃣ **Program Name** | Cybersecurity Program at Networkwalks                             |
| 2️⃣ **Week**         | 04                                                                |
| 3️⃣ **Project:**     | MEDIZORA GENERAL HOSPITAL - Penetration Testing Report            |
| 4️⃣ **Repository:**  | GitHub                                                            |

---

<div align="center">
  
# 👤 Author

</div>

<div align="center">
  
**Ukwueze Uchenna Collins**

**Cybersecurity Intern | Networkwalks | Batch B084**

LinkedIn: www.linkedin.com/in/uchenna-u-6b4377367

</div>

---






