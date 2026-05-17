# 🏰 Windows Server Active Directory Lab

A complete hands-on lab environment demonstrating enterprise Windows Server administration using Active Directory Domain Services (AD DS), DNS, file sharing, security groups, Group Policy, and domain-joined clients.

---

## 📌 Project Overview

This project simulates a real-world corporate IT environment built on Microsoft Windows Server and Windows 10 Pro.

The lab includes:

* Active Directory Domain Services (AD DS)
* DNS configuration
* Organizational Units (OUs)
* Domain users and security groups
* Shared folders with NTFS and Share permissions
* Domain-joined Windows client
* Group Policy Objects (GPO)

---

## 🏗️ Lab Architecture

```text
Domain Name: technova.local

Domain Controller:
- DC01 (Windows Server 2022)

Client Computer:
- CLIENT02 (Windows 10 Pro)

Network:
- Host-Only Network (192.168.56.0/24)

Server IP:
- 192.168.56.10

DNS Server:
- 192.168.56.10
```

---

## 🛠️ Technologies Used

* Microsoft Windows Server 2022 Standard Evaluation
* Windows 10 Pro
* Active Directory Domain Services (AD DS)
* DNS Server
* Group Policy Management
* NTFS Permissions
* Share Permissions
* Oracle VirtualBox

---

## 🌳 Active Directory Structure

### Organizational Units (OUs)

```text
technova.local
├── IT
├── HR
├── Finance
├── Sales
├── Management
├── Computers
└── Groups
```

### Sample Users

* dogukan.caliskan
* ali.yilmaz
* ayse.demir
* mehmet.kaya
* zeynep.celik
* ahmet.arslan

### Security Groups

* GG_IT
* GG_HR
* GG_Finance
* GG_Sales
* GG_Management

---

## 📁 Shared Folders

```text
C:\Shares
├── IT
├── HR
├── Finance
├── Sales
└── Management
```

Each folder is accessible only by its corresponding security group.

---

## 🖥️ Client Domain Join

CLIENT02 was joined to the `technova.local` domain and authenticated using domain user accounts.

Example login:

```text
TECHNOVA\dogukan.caliskan
```

---

## 🛡️ Group Policy Configuration

### Disable Control Panel

A Group Policy Object named **Disable Control Panel** was linked to the `IT` OU.

Configured setting:

```text
User Configuration
└── Policies
    └── Administrative Templates
        └── Control Panel
            └── Prohibit access to Control Panel and PC settings
```

Result:

* IT users are prevented from opening Control Panel and Settings.

---

## 🧪 Validation Tests

* DNS name resolution (`technova.local`)
* Domain join success
* Domain user logon
* File share access based on group membership
* Group Policy application
* Access denied for unauthorized folders

---

## 📸 Screenshots

| Screenshot                                | Description                     |
| ----------------------------------------- | ------------------------------- |
| 01-server-manager.png                     | Server Manager overview         |
| 02-domain-created.png                     | Active Directory domain created |
| 03-ou-structure.png                       | Organizational Unit structure   |
| 04-users-groups.png                       | Users and security groups       |
| 05-shared-folders.png                     | Department shared folders       |
| 06-client-domain-joined.png               | CLIENT02 joined to the domain   |
| 07-gpo-created.png                        | Group Policy created and linked |
| 08-control-panel-blocked.png              | GPO successfully applied        |
| 09-domain-user-login-dogukan-caliskan.png | Domain login screen             |

---

## 📂 Project Structure

```text
windows-server-active-directory-lab/
├── README.md
├── docs/
│   ├── 01-installation.md
│   ├── 02-network-configuration.md
│   ├── 03-active-directory.md
│   ├── 04-users-and-groups.md
│   ├── 05-file-sharing.md
│   ├── 06-client-domain-join.md
│   ├── 07-group-policy.md
│   ├── 08-testing-and-validation.md
│   └── 09-troubleshooting.md
├── screenshots/
└── configs/
    └── environment-info.txt
```

---

## 🎯 Skills Demonstrated

* Windows Server Administration
* Active Directory Domain Services
* DNS Administration
* Organizational Unit Design
* User and Group Management
* File and Folder Permissions
* Group Policy Management
* Domain Join and Client Management
* Troubleshooting and Validation

---

## 👤 Author

**Doğukan Çalışkan**
Computer Engineer

* GitHub: https://github.com/Dowukan
* LinkedIn: [www.linkedin.com/in/doğukan-çalışkan-390734265](https://www.linkedin.com/in/dogukancaliskantr/)]

---

## ⭐ Project Outcome

This project demonstrates the deployment and management of a fully functional enterprise Active Directory environment using Windows Server and Windows clients in a virtualized lab.
