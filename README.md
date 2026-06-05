# Small Company IT Infrastructure

## Project Overview

This project simulates a real-world small company IT infrastructure environment. The objective is to practice common System Administrator tasks such as Active Directory deployment, DNS configuration, domain management, file sharing, access control, and Group Policy management.

### Company Information

**Company Name:** TechCorp

**Employees:** 25

**Departments:**
- IT
- HR
- Finance
- Marketing

---

# Lab Architecture

## Domain Controller (DC01)

**Operating System:** Windows Server

**Roles:**
- Active Directory Domain Services (AD DS)
- DNS Server
- Domain Authentication

### Screenshot
<img width="1019" height="772" alt="Screenshot 2026-06-03 150149" src="https://github.com/user-attachments/assets/966a6640-8fd8-469f-aac3-70dfd212b2d8" />

---

## File Server (FS01)

**Operating System:** Windows Server

**Roles:**
- Shared Folder Management
- Department File Access
- Centralized File Storage

### Screenshot
<img width="1029" height="770" alt="Screenshot 2026-06-03 153445" src="https://github.com/user-attachments/assets/4bb2a353-c89b-40b8-9919-7d282291ef63" />

---

## Client Machine (PC01)

**Operating System:** Windows 10 / Windows 11

**Roles:**
- Employee Workstation
- Domain Joined Client

### Screenshot
<img width="322" height="391" alt="Screenshot 2026-06-04 234025" src="https://github.com/user-attachments/assets/5d27bbe9-d55a-4209-8eb0-f57fb51da3bb" />

---

# Task 1 - Create Company Domain

### Domain Name
techcorp.local

### Configurations Performed
- Installed Active Directory Domain Services
- Promoted server to Domain Controller
- Configured DNS
- Created company domain

### Skills Practiced
- Active Directory Installation
- Domain Controller Deployment
- DNS Configuration

### Screenshot Evidence

#### AD DS Installed
<img width="1019" height="771" alt="Screenshot 2026-06-04 010416" src="https://github.com/user-attachments/assets/84532f5b-370e-4a51-bc7d-e498466389e8" />

#### Domain Controller Promotion
<img width="1023" height="777" alt="Screenshot 2026-06-04 010449" src="https://github.com/user-attachments/assets/42b536e5-3a06-4528-a831-adf7411003c3" />

#### DNS Configuration
<img width="753" height="529" alt="Screenshot 2026-06-04 010610" src="https://github.com/user-attachments/assets/96b81bbe-647b-4fa8-ba13-9be0c827a84c" />

---

# Task 2 - Create Organizational Units

### Organizational Units Created
- IT
- HR
- Finance
- Marketing

### Active Directory Structure

```text
TechCorp
├── IT
├── HR
├── Finance
└── Marketing
```

### Screenshot Evidence

#### Organizational Units
<img width="752" height="527" alt="Screenshot 2026-06-04 011432" src="https://github.com/user-attachments/assets/d025b067-db6f-47c9-b056-31f78e9d30d4" />

---

# Task 3 - Create Employee Accounts

### User Accounts Created
- john.it
- sarah.hr
- mike.finance
- lisa.marketing

### Skills Practiced
- User Management
- Password Management
- Account Administration

### Screenshot Evidence

#### Employee Accounts
<img width="556" height="156" alt="Screenshot 2026-06-04 011924" src="https://github.com/user-attachments/assets/58a4ce98-d583-4eff-8165-2300d9e06f23" />


#### User Properties
<img width="405" height="530" alt="Screenshot 2026-06-04 011645" src="https://github.com/user-attachments/assets/b7a644af-102f-452f-9708-484a106d9178" />
<img width="405" height="535" alt="Screenshot 2026-06-04 011708" src="https://github.com/user-attachments/assets/ad347aac-abdf-4b54-a2b2-612cad36900b" />
<img width="409" height="538" alt="Screenshot 2026-06-04 011725" src="https://github.com/user-attachments/assets/32c741ee-48b6-4cd5-8a19-8edc4d5dd68d" />
<img width="411" height="534" alt="Screenshot 2026-06-04 011742" src="https://github.com/user-attachments/assets/41ac4156-85db-4895-998f-309f68bc8e04" />

---

# Task 4 - Join PC01 to Domain

### Domain Joined
techcorp.local

### Test Login

```text
techcorp\john.it
```

### Skills Practiced
- Domain Joining
- User Authentication
- Client Configuration

### Screenshot Evidence

#### Computer Joined to Domain
<img width="554" height="169" alt="Screenshot 2026-06-04 234325" src="https://github.com/user-attachments/assets/f2614c47-528b-4e0c-8597-a40e9990535d" />

---

# Task 5 - File Server Permissions

### Shared Folders Created
- IT_Share
- HR_Share
- Finance_Share

### Permissions Configured

| Folder | Access Group |
|----------|----------|
| IT_Share | IT Users |
| HR_Share | HR Users |
| Finance_Share | Finance Users |

### Skills Practiced
- NTFS Permissions
- Share Permissions
- Access Control

### Screenshot Evidence

#### Shared Folders
<img width="398" height="450" alt="image" src="https://github.com/user-attachments/assets/5e89d0ac-005f-4914-837a-bbe2c8478029" />
<img width="395" height="444" alt="image" src="https://github.com/user-attachments/assets/407bb3f3-3ee0-4641-8eda-4bde9700614f" />
<img width="402" height="448" alt="image" src="https://github.com/user-attachments/assets/4dfbd6ef-657e-4578-846f-179474b4fa7e" />
<img width="396" height="448" alt="image" src="https://github.com/user-attachments/assets/8965c436-c8c4-4403-8b05-b9a5449c38fb" />

#### Access Test
<img width="1123" height="596" alt="image" src="https://github.com/user-attachments/assets/c5ad8754-0eff-42a3-873c-949276ff047f" />
<img width="1122" height="592" alt="image" src="https://github.com/user-attachments/assets/ffdab089-e9e5-4ac8-9438-1e174b505e84" />
<img width="1129" height="588" alt="image" src="https://github.com/user-attachments/assets/bda74f11-94dc-4b79-98a2-3056bb1596f9" />
<img width="1107" height="588" alt="image" src="https://github.com/user-attachments/assets/cbc3340c-f3af-42ad-aca1-1d72ba6bd9a9" />

---

# Testing Results

### Tests Performed

| Test | Result |
|--------|--------|
| User Login | Success |
| DNS Resolution | Success |
| Domain Join | Success |
| Shared Folder Access | Success |


# Skills Demonstrated

- Windows Server Administration
- Active Directory
- DNS Management
- User and Computer Management
- Group Policy Management
- File Sharing
- Access Control
- Troubleshooting
- Enterprise Environment Administration

---

# Conclusion

This lab simulates a small business IT infrastructure and demonstrates practical System Administration skills commonly required in enterprise environments. The project provides hands-on experience with Active Directory, DNS, file services, user management.

This project was created for learning, practice, and portfolio development purposes.
