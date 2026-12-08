# Active Directory Home Lab — Enterprise IT Support Simulation

## Project Overview

This project simulates an enterprise IT environment for a fictional organization, Northstar Technologies. The objective is to develop hands-on experience with Active Directory administration, Windows desktop support, networking, access management, and Tier 1 help desk troubleshooting.

## Technologies Used

- Oracle VirtualBox
- Windows Server 2022
- Windows 11 Enterprise
- Active Directory Domain Services
- DNS
- Group Policy
- NTFS and SMB permissions
- Command Prompt and PowerShell

## Lab Environment

| Component | Configuration |
|---|---|
| Domain | northstar.test |
| Domain Controller | DC01 |
| Client Workstation | CLIENT01 |
| Network | LABNET |
| Server IP | 192.168.10.10 |
| Client IP | 192.168.10.20 |

## Infrastructure Configuration

- Deployed a virtual Windows Server domain controller.
- Configured Active Directory and DNS.
- Created organizational units for five departments.
- Provisioned employee accounts and departmental security groups.
- Joined a Windows 11 workstation to the domain.

## Help Desk Scenarios

### Password Reset

Simulated a forgotten password, reset the employee's credentials through Active Directory, and verified successful authentication.

### Account Unlock

Configured account lockout policies, simulated a locked account, and restored user access.

### Employee Onboarding

Provisioned a new Finance employee account and assigned appropriate security group membership.

### Employee Offboarding

Disabled a departing employee's account, removed departmental access, and verified authentication was denied.

### DNS Troubleshooting

Diagnosed incorrect DNS configuration using ipconfig, nslookup, and nltest. Restored DNS resolution and domain controller connectivity.

### Network Troubleshooting

Simulated a disconnected network adapter and restored communication with domain services.

### Shared Folder Permissions

Configured departmental SMB and NTFS permissions, tested authorized and unauthorized access, and resolved a simulated permissions issue.

### Group Policy

Implemented a Control Panel restriction and verified policy application using gpresult.

## Real-World Troubleshooting Experience

During the Windows 11 deployment, I encountered virtual machine black screens and Windows Setup failures. I reviewed virtual machine configurations, investigated installation error logs, and successfully completed the workstation deployment.

## Skills Demonstrated

- Active Directory administration
- Password resets and account unlocks
- Employee onboarding and offboarding
- Windows desktop support
- DNS and network troubleshooting
- Security group management
- Group Policy administration
- File and folder permissions
- Technical documentation
- Systematic troubleshooting

## Conclusion

This project provided practical experience performing common enterprise IT support responsibilities within an isolated virtual lab environment.
