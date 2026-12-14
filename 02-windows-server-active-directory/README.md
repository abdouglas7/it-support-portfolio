# Project 02: Windows Server Administration & Active Directory

## Project Overview

This project documents hands-on practice with Windows Server administration and Active Directory Domain Services (AD DS) in the WinLab browser-based simulator.

- **Role practiced:** Junior IT Support Technician
- **Organization:** ABC Solutions (fictional)
- **Server OS displayed:** Windows Server 2025 Datacenter Evaluation
- **Server name:** WIN-X4KE7BP16IO
- **Domain:** `abcsolutions.local`
- **NetBIOS name:** `ABCSOLUTIONS`
- **Practice environment:** [WinLab](https://flametossed.github.io/WinLab/)
- **Project status:** Four phases documented. Phases 1–3 completed; Phase 4 server-side verification completed, with client-side testing unavailable in the simulator.

**Objective:** Build foundational skills in Windows Server navigation, domain configuration, identity administration, security groups, Group Policy, network verification, and troubleshooting.

> **Environment clarification:** WinLab is a browser-based simulator, not a full production Windows Server installation or a live company network. ABC Solutions, its employees, and its domain are fictional. This portfolio documents simulated practice and does not claim production deployment or real-world enterprise administration.

## Environment

| Category | Details |
|---|---|
| Operating system | Windows Server 2025 Datacenter Evaluation (simulated) |
| Server name | WIN-X4KE7BP16IO |
| Domain | abcsolutions.local |
| NetBIOS name | ABCSOLUTIONS |
| Network adapter | Microsoft Hyper-V Network Adapter |
| IPv4 address | 192.168.1.145 |
| Subnet mask | 255.255.255.0 |
| Default gateway | 192.168.1.1 |
| Practice platform | WinLab browser simulator |

---

# Phase 1: Lab Environment Setup

**Objective:** Access the simulated Windows Server environment and become familiar with Server Manager, server identity, and network configuration.

### Activities
1. Opened the WinLab browser-based Windows Server simulator.
2. Explored the simulated desktop and Server Manager dashboard.
3. Reviewed Local Server, All Servers, and File and Storage Services.
4. Inspected the server name, operating system, network adapter, and displayed IPv4 configuration.

### Evidence

![Server Manager Dashboard](screenshots/IMG_1789.jpeg)

![Local Server and Network Configuration](screenshots/IMG_1791.jpeg)

### Outcome

Successfully accessed the simulator, navigated Server Manager, and documented the server's displayed identity and network settings.

**Phase 1: COMPLETED**

---

# Phase 2: Windows Server & Active Directory Configuration

**Objective:** Install the AD DS role, configure a new forest, promote the simulated server to a domain controller, and verify access to Active Directory management tools.

### Activities
1. Used Server Manager's Add Roles and Features Wizard to install Active Directory Domain Services.
2. Configured a new forest with the root domain `abcsolutions.local`.
3. Reviewed domain controller options, including DNS Server and Global Catalog.
4. Ran prerequisite checks and reviewed the DNS delegation warning in the context of creating a new forest without an existing parent DNS zone.
5. Completed the simulated domain controller promotion and restart.
6. Opened Active Directory Users and Computers and verified that the domain appeared in the console.

### Evidence

![AD DS Role Installation](screenshots/IMG_1792.jpeg)

![AD DS Prerequisite Checks](screenshots/IMG_1793.jpeg)

![Domain Controller Verification](screenshots/IMG_1794.jpeg)

![Active Directory Users and Computers](screenshots/IMG_1795.jpeg)

![Active Directory Domain Overview](screenshots/IMG_1796.jpeg)

### Outcome

The AD DS role installation and simulated domain controller promotion workflow completed. The `abcsolutions.local` domain was visible in Active Directory Users and Computers.

**Phase 2: COMPLETED**

---

# Phase 3: User, Group & Policy Management

**Objective:** Organize directory objects with Organizational Units (OUs), create fictional employee accounts, configure departmental security groups, and explore centralized security policy settings.

### 1. Create Organizational Units

Created three departmental OUs under `abcsolutions.local`:

- HR
- IT
- Finance

![Departmental Organizational Units](screenshots/IMG_1799.jpeg)

### 2. Create Employee Accounts

Created three fictional employee accounts and placed each in the corresponding OU:

| Department | Employee | Username | Organizational Unit |
|---|---|---|---|
| HR | Sarah Johnson | `sjohnson` | HR |
| IT | Michael Brown | `mbrown` | IT |
| Finance | Taylor Williams | `twilliams` | Finance |

The account setup used the password-change-at-next-logon option. Passwords are not included in this portfolio.

![Employee Accounts](screenshots/IMG_1800.jpeg)

### 3. Create Security Groups and Assign Membership

Created three Global Security Groups and added the matching employee account to each:

| Security group | Member |
|---|---|
| `HR_Users` | Sarah Johnson (`sjohnson`) |
| `IT_Users` | Michael Brown (`mbrown`) |
| `Finance_Users` | Taylor Williams (`twilliams`) |

![Departmental Security Group Membership](screenshots/IMG_1801.jpeg)

### 4. Explore Group Policy Management

Opened Group Policy Management and reviewed the Default Domain Policy, including:

- Password Policy settings, such as minimum password length
- Account Lockout Policy settings, including threshold and lockout duration
- Security Options, including interactive logon, User Account Control, and network security

The settings were inspected; no policy values were changed.

![Default Domain Policy Review](screenshots/IMG_1802.jpeg)

### Outcome

Created and organized three fictional employee accounts, established matching departmental Global Security Groups, verified the intended group membership, and explored the Default Domain Policy.

**Phase 3: COMPLETED**

---

# Phase 4: Client Connection, Permissions & Troubleshooting

**Status:** Partially completed within WinLab. Server-side network checks and Active Directory verification were completed. Client-side domain joining, domain-account sign-in, and client-side resource-permission testing could not be performed because the simulator did not provide a separate Windows client workstation.

**Objective:** Practice the server-side checks available in the simulator, verify Active Directory information with PowerShell, investigate connectivity and DNS behavior, and document the client-side testing limitation.

## 1. Network Connectivity and Configuration Checks

Used PowerShell and Windows network settings to inspect the simulated server's network configuration.

| Check | Result |
|---|---|
| `ping 192.168.1.145` | Four replies received; 0% packet loss |
| `ipconfig /all` | Displayed IPv4 address, subnet mask, gateway, and DNS configuration |
| `Get-DnsClientServerAddress` | Reported DNS server address `127.0.0.1` for Ethernet |
| `nslookup abcsolutions.local` | Resolved the domain name to `192.168.1.145` |

**DNS observation:** The DNS server shown by `Get-DnsClientServerAddress` and the `nslookup` output was `127.0.0.1`, while the earlier `ipconfig /all` output displayed `192.168.1.1` in its DNS server listing. This difference was recorded rather than assuming the outputs were identical.

## 2. Investigate Active Directory DNS Service Records

Attempted to query the domain controller LDAP service-location (SRV) record:

```powershell
nslookup -type=SRV _ldap._tcp.dc._msdcs.abcsolutions.local 127.0.0.1
```

The query timed out in the simulator. A basic lookup of `abcsolutions.local` had succeeded, so the results show that basic name resolution worked while this SRV lookup did not complete successfully in the simulated environment.

The `nltest /dsgetdc:abcsolutions.local` command was also attempted but was not recognized by the simulator.

## 3. Verify the Active Directory Domain with PowerShell

Used:

```powershell
Get-ADDomain
```

The command returned domain information confirming:

- DNS root and forest: `abcsolutions.local`
- NetBIOS name: `ABCSOLUTIONS`
- Domain mode: `Windows2025Domain`
- Distinguished name: `DC=abcsolutions,DC=local`
- Domain controller infrastructure roles associated with `WIN-X4KE7BP16IO.abcsolutions.local`

![PowerShell Active Directory Domain Verification](screenshots/IMG_1810.jpeg)

## 4. Verify Employee Accounts

Used:

```powershell
Get-ADUser -Filter * -SearchBase "DC=abcsolutions,DC=local" | Select-Object Name,SamAccountName
```

The results included the three created employee accounts:

- Sarah Johnson — `sjohnson`
- Michael Brown — `mbrown`
- Taylor Williams — `twilliams`

The standard Administrator, Guest, and krbtgt accounts were also returned.

## 5. Verify Departmental Group Membership

Used `Get-ADGroupMember` to inspect each departmental security group. The results confirmed:

| Command | Verified member |
|---|---|
| `Get-ADGroupMember HR_Users` | Sarah Johnson (`sjohnson`) |
| `Get-ADGroupMember IT_Users` | Michael Brown (`mbrown`) |
| `Get-ADGroupMember Finance_Users` | Taylor Williams (`twilliams`) |

![PowerShell Departmental Group Membership Verification](screenshots/IMG_1812.jpeg)

## 6. Client-Connection and Permission Testing Limitation

The available WinLab environment provided a simulated Windows Server desktop but no separate Windows client workstation. As a result, an actual workstation domain join, domain-user client sign-in, and client-side resource permission test could not be demonstrated.

These steps are documented as unavailable in the current simulator rather than reported as completed. The server-side domain, user, group, and network checks above were completed.

### Phase 4 Outcome

Practiced basic connectivity testing, DNS lookup, network configuration review, PowerShell-based domain verification, user enumeration, and security group membership checks. Also identified a DNS SRV query timeout and documented the lack of a separate client workstation.

**Phase 4: PARTIALLY COMPLETED — SERVER-SIDE CHECKS VERIFIED; CLIENT-SIDE TESTING UNAVAILABLE IN WINLAB**

---

## Consolidated Project Status

| Phase | Description | Status |
|---|---|---|
| Phase 1 | Lab Environment Setup | Completed |
| Phase 2 | Windows Server & Active Directory Configuration | Completed |
| Phase 3 | User, Group & Policy Management | Completed |
| Phase 4 | Client Connection, Permissions & Troubleshooting | Server-side checks completed; client testing unavailable in simulator |

## Skills and Concepts Practiced

- Windows Server navigation and Server Manager
- Active Directory Domain Services and domain concepts
- Forest and domain configuration workflow
- Organizational Units and user account administration
- Global Security Groups and group membership
- Group Policy Management and security policy review
- PowerShell Active Directory cmdlets: `Get-ADDomain`, `Get-ADUser`, and `Get-ADGroupMember`
- Network verification with `ping`, `ipconfig`, and `nslookup`
- DNS client configuration inspection
- Troubleshooting and documenting unexpected results
- Distinguishing simulated practice from production experience

## Conclusion

This project provided structured practice with Windows Server and Active Directory administration in a browser-based simulator. The work progressed from exploring the server environment and configuring a simulated domain to organizing employee identities, creating security groups, reviewing Group Policy, and performing server-side network and directory verification.

The project also reinforced an important troubleshooting habit: record the actual result, investigate discrepancies, and clearly distinguish successful checks from timeouts or platform limitations.

**Project 02 status: Four phases documented. Phases 1–3 are complete; Phase 4 is partially complete, with server-side checks documented and client-side domain joining, sign-in, and resource-permission testing unavailable because WinLab does not provide a separate Windows client workstation.**
