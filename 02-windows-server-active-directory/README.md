# Project 02: Windows Server Administration & Active Directory

## 1. Project Overview

This project documents a hands-on Windows Server administration exercise focused on preparing a server environment and configuring Active Directory Domain Services (AD DS).

- **Role:** Junior IT Support Technician
- **Organization:** ABC Solutions (fictional practice environment)
- **Server OS displayed:** Windows Server 2025 Datacenter Evaluation
- **Domain:** `abcsolutions.local`
- **NetBIOS name:** `ABCSOLUTIONS`
- **Practice environment:** WinLab browser-based Windows Server simulator
- **Project status:** Phases 1 and 2 completed; Phases 3 and 4 planned

**Objective:** Build foundational familiarity with Windows Server administration and Active Directory, including server configuration, domain setup, and directory management.

## 2. Learning Objectives

- Navigate Windows Server and Server Manager.
- Review server identity and network configuration.
- Understand server roles and features.
- Install Active Directory Domain Services.
- Configure a new forest and promote a server to a domain controller.
- Verify the domain through Active Directory Users and Computers.
- Prepare for user, group, policy, and client administration.

## 3. Environment and Tools

| Category | Details |
|---|---|
| Operating system | Windows Server 2025 Datacenter Evaluation |
| Server name displayed | WIN-X4KE7BP16IO |
| Management interface | Server Manager |
| Directory service | Active Directory Domain Services |
| Domain | abcsolutions.local |
| NetBIOS name | ABCSOLUTIONS |
| Network adapter | Microsoft Hyper-V Network Adapter |
| IPv4 address displayed | 192.168.1.145 |
| Subnet mask | 255.255.255.0 |
| Gateway / DNS displayed | 192.168.1.1 |
| Practice platform | WinLab |

**Environment clarification:** WinLab is a browser-based simulator, not a full production Windows Server installation or a live company network. ABC Solutions and its domain are fictional. Screenshots and findings document simulated practice and are not represented as production administration.

---

# Phase 1: Lab Environment Setup

## 1. Phase Overview

The first phase focused on accessing the Windows Server learning environment and becoming familiar with the server desktop, Server Manager, system identity, and network configuration.

**Objective:** Establish and document the practice environment before making server configuration changes.

## 2. Access the Server Environment and Explore Server Manager

**Tool:** WinLab — Windows Server 2025 simulator

**Procedure:**
1. Opened the WinLab browser-based simulator.
2. Accessed the simulated Windows Server desktop.
3. Opened Server Manager.
4. Reviewed Dashboard, Local Server, All Servers, and File and Storage Services.
5. Identified the Manage, Tools, View, and Help menus.

**Screenshot — Server Manager Dashboard**

![Server Manager Dashboard](screenshots/IMG_1789.jpeg)

**Finding:** The simulated Windows Server desktop and Server Manager dashboard were accessible. Server Manager provides a central interface for reviewing and administering server roles, features, and configuration.

**Purpose:** Become familiar with the Windows Server management environment before installing roles or changing configuration.

## 3. Review Server Identity and Network Configuration

**Tool:** Server Manager → Local Server

**Procedure:**
1. Opened the Local Server view.
2. Reviewed the operating system and computer name.
3. Reviewed the network adapter and IPv4 configuration.
4. Recorded the displayed IP address, subnet mask, gateway, and DNS information.

**Screenshot — Local Server and Network Configuration**

![Local Server and Network Configuration](screenshots/IMG_1791.jpeg)

**Recorded configuration:**

| Setting | Observed value |
|---|---|
| Computer name | WIN-X4KE7BP16IO |
| Operating system | Windows Server 2025 Datacenter Evaluation |
| Network adapter | Microsoft Hyper-V Network Adapter |
| DHCP | Enabled |
| IPv4 address | 192.168.1.145 |
| Subnet mask | 255.255.255.0 |
| Gateway | 192.168.1.1 |
| DNS server | 192.168.1.1 |

**Finding:** The Local Server page provided access to the server's identity and network information. DHCP was enabled, and the server displayed an IPv4 address of 192.168.1.145.

**Purpose:** Understand where to locate core server configuration details and recognize the network information used when diagnosing connectivity and domain-related issues.

## 4. Phase 1 Outcome

The browser-based Windows Server environment was accessed, Server Manager was explored, and the server's displayed identity and network configuration were documented.

**Phase 1 Status: COMPLETED**

---

# Phase 2: Windows Server Installation & Active Directory Configuration

## 1. Phase Overview

The second phase focused on installing the Active Directory Domain Services role, creating a new forest, promoting the simulated server to a domain controller, and verifying access to the Active Directory management console.

**Objective:** Configure a simulated Active Directory domain for the fictional ABC Solutions environment.

## 2. Install the Active Directory Domain Services Role

**Tool:** Server Manager → Manage → Add Roles and Features

**Procedure:**
1. Opened the Add Roles and Features Wizard.
2. Selected role-based or feature-based installation.
3. Selected the local server from the server pool.
4. Selected Active Directory Domain Services under Server Roles.
5. Accepted the required features when prompted.
6. Reviewed the selections and started installation.
7. Confirmed that the role installation completed.

**Screenshot — Active Directory Domain Services Role Installed**

![AD DS Role Installed](screenshots/IMG_1792.jpeg)

**Finding:** The simulator displayed the Active Directory Domain Services role installation as completed.

**Purpose:** Install the directory service role required to configure the server as a domain controller.

## 3. Configure the New Active Directory Forest

**Tool:** Server Manager → Promote this server to a domain controller

**Procedure:**
1. Selected the option to add a new forest.
2. Entered `abcsolutions.local` as the root domain name.
3. Reviewed the domain controller options.
4. Kept DNS Server and Global Catalog selected; left RODC unselected.
5. Set a lab-only Directory Services Restore Mode (DSRM) password.
6. Reviewed the automatically generated NetBIOS name, `ABCSOLUTIONS`.
7. Kept the default database, log, and SYSVOL paths.
8. Reviewed the configuration and ran prerequisite checks.

**Screenshot — Active Directory Prerequisite Checks**

![AD DS Prerequisite Checks](screenshots/IMG_1793.jpeg)

**Finding:** The prerequisite checks passed, allowing the domain controller configuration process to continue. A DNS delegation warning appeared because the new domain was being created without an existing parent DNS zone; this was reviewed in the context of creating a new forest.

**Purpose:** Configure the domain identity and required domain controller settings before promotion.

## 4. Promote the Server to a Domain Controller

**Tool:** Active Directory Domain Services Configuration Wizard

**Procedure:**
1. Reviewed the new forest configuration for `abcsolutions.local`.
2. Confirmed the domain and NetBIOS names.
3. Started the domain controller promotion process.
4. Allowed the simulator to complete the configuration and restart.
5. Signed back in and returned to Server Manager.
6. Reviewed the Local Server domain information.

**Screenshot — Domain Controller Verification**

![Domain Controller Verification](screenshots/IMG_1794.jpeg)

**Finding:** After the simulated promotion and restart, the server displayed the ABC Solutions domain, `abcsolutions.local`.

**Purpose:** Understand the process of promoting a Windows Server to a domain controller and verify the resulting domain configuration in the simulated environment.

## 5. Access Active Directory Users and Computers

**Tool:** Server Manager → Tools → Active Directory Users and Computers

**Procedure:**
1. Opened the Tools menu in Server Manager.
2. Selected Active Directory Users and Computers.
3. Reviewed the directory management console.
4. Located the `abcsolutions.local` domain in the navigation tree.

**Screenshot — Active Directory Users and Computers Access**

![Active Directory Users and Computers](screenshots/IMG_1795.jpeg)

**Finding:** The Active Directory Users and Computers console opened, and the ABC Solutions domain was available in the console navigation tree.

**Purpose:** Verify access to the management console used to work with domain users, computers, groups, and organizational units.

## 6. Verify the Active Directory Domain

**Tool:** Active Directory Users and Computers

**Procedure:**
1. Expanded the `abcsolutions.local` domain in the console.
2. Reviewed the domain overview and available directory containers.
3. Confirmed that the domain was visible within the management console.

**Screenshot — Active Directory Domain Overview**

![Active Directory Domain Overview](screenshots/IMG_1796.jpeg)

**Finding:** The `abcsolutions.local` domain was visible in Active Directory Users and Computers, confirming access to the simulated domain management environment.

**Purpose:** Establish a verified starting point for the next phase, which will focus on organizational units, users, and security groups.

## 7. Phase 2 Outcome

The Active Directory Domain Services role was installed in the simulator, a new forest named `abcsolutions.local` was configured, and the server completed the simulated domain controller promotion workflow. Active Directory Users and Computers was opened, and the domain was visible in the console.

**Phase 2 Status: COMPLETED**

**Important limitation:** These results were produced in WinLab's simulated environment. They demonstrate familiarity with the workflow and interface but do not establish that a production Windows Server or live domain controller was deployed.

---

## 4. Consolidated Project Status

| Phase | Description | Status |
|---|---|---|
| Phase 1 | Lab Environment Setup | Completed |
| Phase 2 | Windows Server Installation & Active Directory Configuration | Completed |
| Phase 3 | User, Group & Policy Management | Planned |
| Phase 4 | Client Connection, Permissions & Troubleshooting | Planned |

## 5. Key Concepts Practiced

- **Windows Server:** A server operating system designed to provide network services and centrally managed resources.
- **Server Manager:** The administrative interface used to manage server roles, features, and configuration.
- **Active Directory (AD):** Microsoft's directory service for organizing and managing network identities and resources.
- **Active Directory Domain Services (AD DS):** The Windows Server role that provides domain-based directory services.
- **Domain:** A logical environment for centrally managing users, computers, and other resources.
- **Domain Controller:** A server that hosts AD DS and participates in authenticating and managing domain resources.
- **Forest:** The top-level Active Directory structure that contains one or more domains.
- **DNS:** The naming service used to resolve names to network addresses and support domain operations.
- **NetBIOS name:** A shorter legacy-compatible name associated with the domain.
- **Active Directory Users and Computers:** An administrative console for managing directory objects such as users, groups, and computers.

## 6. What I Learned

Through the first two phases, I practiced navigating a Windows Server environment, reviewing server and network configuration, identifying server roles, installing AD DS, configuring a new forest, understanding domain controller promotion, recognizing the relationship between Active Directory and DNS, and accessing the directory management console.

I also practiced distinguishing between an observation, a completed simulated configuration step, and a production deployment.

## 7. Next Steps

**Phase 3 — User, Group & Policy Management**
- Create organizational units for HR, IT, and Finance.
- Create fictional department user accounts.
- Practice enabling, disabling, and resetting accounts.
- Create security groups and assign group memberships.
- Explore Group Policy Management and configure a basic policy.

**Phase 4 — Client Connection, Permissions & Troubleshooting**
- Connect a client environment to the domain if supported by the lab platform.
- Practice domain sign-in and computer verification.
- Explore resource permissions and group-based access.
- Troubleshoot common domain, DNS, sign-in, and policy issues.
- Document findings and outcomes.

## 8. Conclusion

The first two phases established the foundation for a simulated Windows Server and Active Directory environment. The server interface and network configuration were reviewed, the AD DS role was installed, a new forest was configured, and the domain was verified through Active Directory Users and Computers.

The remaining phases will build on this foundation by practicing identity management, security groups, policy configuration, client connectivity, and troubleshooting.

**Project 02 is in progress:** Phases 1 and 2 completed. Phases 3 and 4 remain planned.
