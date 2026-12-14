# Lab 02 — Screenshot Index

This folder contains visual evidence for the Windows Server and Active Directory practice project. Screenshots are referenced in the [main Lab 02 README](../README.md).

## Phase 1 — Lab Environment Setup

| File | Screenshot | Description |
|---|---|---|
| `IMG_1789.jpeg` | Server Manager Dashboard | Access to the simulated Windows Server desktop and Server Manager dashboard. |
| `IMG_1791.jpeg` | Local Server and Network Configuration | Server identity, operating system, network adapter, and displayed IPv4 configuration. |

## Phase 2 — Windows Server & Active Directory Configuration

| File | Screenshot | Description |
|---|---|---|
| `IMG_1792.jpeg` | AD DS Role Installation | Completion of the Active Directory Domain Services role installation in WinLab. |
| `IMG_1793.jpeg` | AD DS Prerequisite Checks | Prerequisite checks reviewed before domain controller promotion. |
| `IMG_1794.jpeg` | Domain Controller Verification | Server displayed the ABC Solutions domain after simulated promotion and restart. |
| `IMG_1795.jpeg` | Active Directory Users and Computers | Directory management console opened from Server Manager. |
| `IMG_1796.jpeg` | Active Directory Domain Overview | The `abcsolutions.local` domain displayed in the directory management console. |

## Phase 3 — User, Group & Policy Management

| File | Screenshot | Description |
|---|---|---|
| `IMG_1799.jpeg` | Departmental Organizational Units | HR, IT, and Finance OUs created under the domain. |
| `IMG_1800.jpeg` | Employee Accounts | Three fictional employee accounts created and placed in their corresponding OUs. |
| `IMG_1801.jpeg` | Departmental Security Groups | Global Security Groups created and employee memberships assigned. |
| `IMG_1802.jpeg` | Default Domain Policy Review | Password, account lockout, and security options inspected in Group Policy Management. |

## Phase 4 — Client Connection, Permissions & Troubleshooting (Partially Completed)

| File | Screenshot | Description |
|---|---|---|
| `IMG_1810.jpeg` | Active Directory Domain Verification | PowerShell `Get-ADDomain` output confirming domain and forest information. |
| `IMG_1812.jpeg` | Departmental Group Membership Verification | PowerShell `Get-ADGroupMember` results confirming the correct HR, IT, and Finance group memberships. |

**Phase 4 status:** Server-side connectivity and Active Directory verification are documented by the screenshots above. Client-side domain joining, domain-account sign-in, and client-side resource-permission testing were not completed because WinLab did not provide a separate Windows client workstation.

**Evidence note:** WinLab is a browser-based simulator. These screenshots document simulated configuration and testing, not production administration.
