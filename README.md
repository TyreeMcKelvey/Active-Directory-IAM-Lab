# Active Directory Identity Lifecycle Management Lab



## Project Overview



This project demonstrates hands-on Identity and Access Management (IAM) skills through a simulated enterprise Active Directory environment.



I built a Windows Server 2025 domain controller using Hyper-V and performed identity provisioning, group-based access management, and Joiner-Mover-Leaver (JML) lifecycle operations.



The objective was to strengthen my practical IAM skills while transitioning from Desktop Support into an Identity and Access Management role.



## Lab Environment



- Host: Lenovo ThinkPad X13 Gen 1

- Operating System: Windows 11 Pro

- Virtualization: Microsoft Hyper-V

- Server: Windows Server 2025

- Directory Service: Active Directory Domain Services

- Domain: corp.lab

- Virtual Machine: DC01



## Project Objectives



1. Deploy an Active Directory environment.

2. Create Organizational Units for different departments.

3. Provision and manage user identities.

4. Implement security group-based access assignments.

5. Simulate Joiner, Mover, and Leaver workflows.

6. Verify account and group membership changes.



## Session 1: Active Directory Environment Setup



- Installed and configured Hyper-V.

- Created the DC01 virtual machine.

- Installed Windows Server 2025.

- Installed Active Directory Domain Services.

- Created the corp.lab domain.

- Created Organizational Units for Finance, IT, HR, Disabled Users, and Service Accounts.


**Lab Evidence :**

- [View Session 1 Screenshot](Screenshots/Session1/OU-Structure-01.png)



## Session 2: User Provisioning



- Created John Smith (jsmith).

- Assigned the account to the Finance OU.

- Created the GG-Finance security group.

- Added John Smith to GG-Finance.

**Lab Evidence:**
- [View User Creation Screenshot](Screenshots/Session2/User-Creation-01.png)
- [View Group Membership Screenshot](Screenshots/Session2/Group-Membership-01.png) 



## Session 3: Department-Based Access Management



- Created Sarah Jones (sjones) in HR.

- Created Mike Adams (madams) in IT.

- Created GG-HR and GG-IT security groups.

- Assigned users to their respective departmental groups.

**Lab Evidence**

- [View HR User Creation](Screenshots/Session3/HR-User-Creation-01.png)
- [View HR Group Membership](Screenshots/Session3/HR-Group-Memberships-01.png)
- [View IT User Creation](Screenshots/Session3/IT-User-Creation-01.png)
- [View IT Group Membership](Screenshots/Session3/IT-Group-Membership-01.png)


## Session 4: Joiner Process



Scenario: A new employee joins Finance.



- Created Emily Carter (ecarter).

- Placed the account in the Finance OU.

- Assigned GG-Finance membership.

- Verified group membership.

**Lab Evidence:**
- [View Joiner User Creation](Screenshots/Session4/Joiner-User-Creation-01.png)
- [View Joiner Group Assignment](Screenshots/Session4/Joiner-Group-Assingment-01.png)
- [View Joiner Verification](Screenshots/Session4/Joiner-Verification-01.png)



## Session 5: Mover Process



Scenario: John Smith transfers from Finance to IT.



- Moved the account from the Finance OU to the IT OU.

- Removed GG-Finance membership.

- Added GG-IT membership.

- Verified the updated group memberships.

**Lab Evidence**

- [View Mover OU Transfer](Screenshots/Session5/Mover-OU-transfer-01.png)
- [View Mover Group Change](Screenshots/Session5/Mover-group-Change-01.png)
- [View Mover Verification](Screenshots/Session5/Mover-Verification-01.png)



## Session 6: Leaver Process



Scenario: John Smith leaves the organization.



- Disabled the Active Directory account.

- Removed GG-IT membership.

- Moved the account to the Disabled Users OU.

- Verified account status and group membership.

**Lab Evidence**

- [View Account Disabled](Screenshots/Session6/Leaver-Account-Disabled-01.png)
- [View Access Removal](Screenshots/Session6/Leaver-Access-Removal-01.png)
- [View Disabled Users OU](Screenshots/Session6/Leaver-OU-Move-01.png)
- [View Leaver Verification 1](Screenshots/Session6/Leaver-Verfication-01.png)
- [View Leaver Verification 2](Screenshots/Session6/Leaver-Verfication-02.png)



## Skills Demonstrated



- Active Directory Administration

- Identity Provisioning

- Account Deprovisioning

- Security Group Management

- Group-Based Access Control

- Role-Based Access Control (RBAC) Concepts

- Joiner-Mover-Leaver Lifecycle Management

- Access Verification

- Least Privilege Principles

- Windows Server Administration

- Hyper-V Administration



## Challenges and Lessons Learned



One challenge involved running Windows Server on a laptop with 8 GB RAM.



I adjusted the Hyper-V virtual machine's memory allocation to resolve startup issues.



I also gained practical experience organizing Active Directory objects, managing security group memberships, and verifying identity lifecycle changes.



## Project Outcome



Successfully built an Active Directory lab and completed simulated identity lifecycle management workflows.



This project demonstrates foundational IAM administration skills and provides a basis for future Microsoft Entra ID and identity governance projects.



## Disclaimer



This project was completed in an isolated personal lab using fictional employee accounts. No production systems or employer information were used.

