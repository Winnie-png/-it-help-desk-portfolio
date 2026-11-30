Project 02: Active Directory Administration

Category: Windows Server / Identity and Access Management
Environment: Windows Server 2025 — WinLab
Domain: "contoso.local"
Domain Controller: "DC01"
Status: Completed

1. Project Overview

This project involved configuring an Active Directory environment and performing common user and computer account administration tasks.

The objective was to understand how organisations can centrally manage users, groups, computers and access within a Windows domain.

2. Domain Configuration

I configured a Windows Server environment with the following settings:

- Renamed the server to "DC01".
- Configured a static IPv4 address: "192.168.1.10".
- Configured the subnet mask: "255.255.255.0".
- Configured the default gateway and DNS server: "192.168.1.1".
- Installed the Active Directory Domain Services role.
- Created a new forest with the domain name "contoso.local".
- Configured the NetBIOS domain name as "CONTOSO".

3. Organisational Unit Management

Created the following organisational units:

- Sales — to organise Sales department accounts.
- Workstations — to organise computer accounts.

Organisational units provide a way to structure directory objects and support the application of administrative policies.

4. User and Group Administration

Performed the following tasks:

- Created the user account for Jane Reed.
- Enabled the account.
- Configured the option requiring a password change at the next logon.
- Created a group named "Sales Staff".
- Configured the group as a Global Security group.
- Added Jane Reed to the "Sales Staff" group.
- Disabled a contractor account.

5. Computer Account Management

Created a computer account named "Client01" and placed it in the "Workstations" organisational unit.

6. Skills Demonstrated

- Active Directory Domain Services configuration
- Windows Server administration
- Domain and forest creation
- Organisational unit management
- User account creation and administration
- Security group configuration and membership
- Computer account management
- Account enablement and disabling
- Password policy settings

7. Practical Takeaways

Active Directory provides centralised management of identities and computer resources.

- Organisational Units help organise directory objects and delegate administration.
- Security groups make it easier to manage access through group membership.
- Global groups can contain users from their own domain and can be used to assign permissions.
- Disabling an account prevents it from being used to authenticate while preserving the account object.

Important administrative consideration: Creating a new forest establishes a new Active Directory environment. In a real organisation, this is not a routine change. An administrator must first assess the existing infrastructure, business requirements and authorisation before implementing and verifying such a change.

8. Learning Environment

"WinLab — Windows Server Learning Environment" (https://flametossed.github.io/WinLab/)

---

This project documents practical Active Directory administration exercises.
