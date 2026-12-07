# Windows Server 2025 – Active Directory Lab
## Project Overview

Building and configuring a Windows Server 2025 Active Directory environment to simulate a corporate IT infrastructure.

## Server Information

- Operating System: Windows Server 2025 Standard Evaluation
- Server Name: TECHCORP-DC01
- Domain Name: techcorp.local
- NetBIOS Name: TECHCORP
- IPv4 Address: 192.168.10.10
- Server Role: Domain Controller
- Active Directory Domain Services: Installed
- DNS Server: Installed
- Global Catalog: Enabled
- Forest Functional Level: Windows Server 2025

## Project Objectives
- [x] Configure Windows Server 2025
- [x] Rename the server
- [x] Configure static IPv4 addressing
- [x] Configure DNS
- [x] Install Active Directory Domain Services
- [x] Promote server to Domain Controller
- [x] Create a new Active Directory forest
- [x] Create Organizational Units
- [x] Create domain user accounts
- [x] Create security groups
- [] Configure Group Policy
- [] Join Windows 11 client to the domain
- [] Test domain authentication
- [] Verify configurations using PowerShell

## Phase 1 – Server Configuration
- [x] Install Windows Server 2025
- [x] Configure server hostname
- [x] Configure static IP address
- [x] Configure DNS settings
- [x] Install AD DS role
- [x] Install DNS role
- [x] Promote server to Domain Controller
- [x] Create techcorp.local domain

## Phase 2 – Active Directory Management
- [x] Create **5** Organizational Units
- [x] Create **3** domain user accounts
- [x] Create **3** security groups
- [x] Assign **3** users to security groups
- [x] Verify Active Directory objects using PowerShell

## Phase 3 – Group Policy Management
## Domain Password Policy
Configure domain-wide password security requirements.

- Set minimum password length to 12 characters
- Enable password complexity requirements
- Configure password history (10 passwords)
- Configure maximum password age (90 days)
- Configure minimum password age (1 day)



## Account Lockout Policy
Configure account protection against repeated failed login attempts.

- Set account lockout threshold (5 attempts)
- Configure account lockout duration (15 minutes)
- Configure lockout observation window (15 minutes)

## IT Department Group Policy
**GPO:** TechCorp - IT Workstation Policy

- [x] Create IT department GPO
- [] Configure Control Panel restrictions
- [] Configure local Administrator account naming policy
- [] Verify policy application on domain client

## HR Department Group Policy
- [x] Create HR department GPO
- [x] Configure HR workstation restrictions
- [x] Configure Command Prompt restrictions 
- [x] Disable Command Prompt script processing 
- [] Verify policy application on domain client

## Finance Department Group Policy
- [x] Create Finance department GPO
- [x] Configure Finance workstation restrictions
- [x] Verify policy application

## Group Policy Verification
- [x] Configure domain password policy using Powershell 
- [x] Verify domain password policy using Powershell
- [] Apply policies using **gpupdate /force**
- [] Verify effective domain password policy using PowerShell
- [] Verify applied policies using **gpresult**
- [] Capture Group Policy configuration screenshots

## Phase 4 – Domain Client Integration
- Set up Windows 11 client
- Configure client DNS
- Join client to techcorp.local
- Verify domain login
- Test domain user authentication

## Phase 5 – Testing and Verification
- Verify Active Directory domain
- Verify Domain Controller identity
- Verify AD DS service status
- Verify DNS service status
- Run DCDIAG diagnostics
- Verify DNS name resolution
- Test domain authentication
- Verify Group Policy application

## Technologies Used
- Windows Server 2025
- Active Directory Domain Services (AD DS)
- DNS
- PowerShell
- Group Policy Management
- Windows 11
- Oracle VirtualBox
- GitHub

## Skills Demonstrated
- Windows Server Administration
- Active Directory Administration
- Domain Controller Deployment
- DNS Configuration
- IP Address Management
- PowerShell Scripting
- User and Group Management
- Group Policy Administration
- IT Infrastructure Troubleshooting
- Technical Documentation
- Virtual Machine Management

## Project Screenshots
Screenshots and documentation will be added throughout each project phase.

## Phase 1 – Server Configuration
- Server hostname and system information
- Static IPv4 configuration
- DNS configuration
- AD DS and DNS role installation
- Domain Controller promotion

## Phase 2 – Active Directory Management
- Organizational Unit structure
- Domain user accounts
- Security groups and memberships
- PowerShell verification

## Phase 3 – Group Policy Management
- Group Policy Management Console
- Domain password policy configuration
- Account lockout policy configuration
- Department-specific GPOs
- PowerShell policy verification
- Group Policy application results

## Phase 4 – Domain Client Integration
- Windows 11 client configuration
- Domain join confirmation
- Domain user login
- Client authentication verification

## Phase 5 – Testing and Verification
- DCDIAG results
- DNS resolution tests
- Active Directory service status
- Group Policy results

## Project Status
Currently building and configuring the TechCorp Active Directory environment.

**Completed:** Phase 1 – Server Configuration and Phase 2 – Active Directory Management.

**In Progress:** 
- Phase 3 – Group Policy Management.
- Finance Workstation Policy implementation and verification
