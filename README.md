# Active Directory Security Lab

## Project Overview

This hands-on cybersecurity and IT administration project simulates an enterprise Active Directory environment using Windows Server 2025. The project focuses on identity and access management, domain administration, security policy enforcement, authentication monitoring, account recovery, and role-based access control.

## Tools and Technologies

- Windows Server 2025 Standard Evaluation
- Oracle VirtualBox
- Active Directory Domain Services (AD DS)
- Domain Name System (DNS)
- Group Policy Management
- Windows PowerShell
- Windows Event Viewer
- NTFS Permissions
- Server Message Block (SMB)
- Bitwarden Password Manager

## Lab Environment

| Component | Configuration |
|---|---|
| Domain Controller | DC01 |
| Operating System | Windows Server 2025 |
| Domain | corp.example.test |
| NetBIOS Name | CORP |
| Static IP Address | 192.168.50.10 |
| Subnet Mask | 255.255.255.0 |
| DNS Server | 192.168.50.10 |
| Environment | Isolated VirtualBox Lab |

## Project Objectives

- Deploy and configure Active Directory Domain Services and DNS.
- Implement enterprise organizational units and user accounts.
- Configure security groups and role-based access control.
- Enforce domain password and account lockout policies.
- Configure and verify security auditing.
- Simulate and detect failed authentication attempts.
- Perform account lockout recovery.
- Implement secure departmental file sharing.
- Validate authorized and unauthorized effective access.

## 1. Active Directory Deployment

Installed Windows Server 2025, configured a static IP address, installed AD DS and DNS, and promoted the server to a domain controller for corp.example.test.

Verified domain configuration and DNS resolution using PowerShell.

## 2. Organizational Units and User Management

Created five organizational units:

- Administration
- Human Resources
- IT
- Workstations
- Security Groups

Created six simulated employee accounts.

| Employee | Username | Department |
|---|---|---|
| James Wilson | jwilson | Administration |
| Sarah Miller | smiller | Administration |
| Emily Davis | edavis | Human Resources |
| Michael Brown | mbrown | Human Resources |
| Daniel Scott | dscott | IT |
| Jessica Taylor | jtaylor | IT |

## 3. Role-Based Access Control

Created three Global Security Groups and assigned employees according to their departments.

| Security Group | Members |
|---|---|
| Administration-Users | jwilson, smiller |
| HR-Users | edavis, mbrown |
| IT-Users | dscott, jtaylor |

Verified group memberships using PowerShell.

## 4. Group Policy Configuration

### Password Policy

| Policy | Configuration |
|---|---|
| Password History | 24 passwords |
| Minimum Password Length | 14 characters |
| Minimum Password Age | 1 day |
| Maximum Password Age | No periodic expiration |
| Password Complexity | Enabled |
| Reversible Encryption | Disabled |

### Account Lockout Policy

| Policy | Configuration |
|---|---|
| Lockout Threshold | 5 failed attempts |
| Lockout Duration | 15 minutes |
| Counter Reset | 15 minutes |

Applied and verified domain policies using PowerShell.

## 5. Security Auditing and Event Monitoring

Configured advanced audit policies for authentication and user account management.

Analyzed Windows Security logs using Event Viewer.

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4634 | Account logoff |
| 4672 | Special privileges assigned |
| 4740 | Account lockout |

## 6. Authentication Security Testing

Conducted controlled failed authentication attempts against a test domain account.

Successfully demonstrated:

- Failed logon detection.
- Automatic account lockout.
- Account lockout event detection.
- Administrative account recovery.
- Verification of restored account status.

Troubleshot missing account lockout events by enabling User Account Management auditing and repeating the test.

## 7. NTFS and SMB File Sharing

Created three departmental folders and configured restrictive NTFS and SMB permissions.

| Department | Authorized Security Group | NTFS Access | SMB Access |
|---|---|---|---|
| Administration | Administration-Users | Modify | Change |
| Human Resources | HR-Users | Modify | Change |
| IT | IT-Users | Modify | Change |

Administrators retained Full Control.

Implemented the principle of least privilege by restricting departmental access through security group memberships.

## 8. Access Control Verification

| Test | Expected Result | Result |
|---|---|---|
| Administration employee accessing Administration folder | Allowed | Passed |
| Administration employee accessing HR folder | Restricted | Passed |
| Failed authentication detection | Event 4625 | Passed |
| Account lockout detection | Event 4740 | Passed |
| Administrative account recovery | Account unlocked | Passed |
| Domain DNS resolution | Successful resolution | Passed |

Folder permissions were evaluated using Windows Effective Access. Live SMB access from a separate domain-joined workstation was outside the scope of this lab.

## Skills Demonstrated

- Active Directory Administration
- Identity and Access Management (IAM)
- Role-Based Access Control (RBAC)
- Windows Server Administration
- Group Policy Management
- DNS Configuration
- Security Event Analysis
- Authentication Troubleshooting
- Account Management and Recovery
- NTFS and SMB Permissions
- PowerShell
- Virtualization
- Technical Documentation

## Project Documentation

The repository contains 25 screenshots documenting the lab configuration, security controls, troubleshooting, verification, and completed VirtualBox snapshot.

## Conclusion

This project demonstrates practical experience implementing, administering, securing, and troubleshooting a Windows Active Directory environment. It applies enterprise security concepts including least privilege, centralized identity management, authentication auditing, and access control.

## Disclaimer

This project was conducted in an isolated, authorized virtual lab for educational and professional development purposes. All employee accounts are fictional, and no production systems were involved.
