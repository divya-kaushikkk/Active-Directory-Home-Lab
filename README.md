# Active-Directory-Home-Lab

## Setup
VirtualBox, Windows Server 2022 (domain controller and DNS) and a Windows 11 Pro client on the domain divya.com.

## What I did
- Created users, a group and an OU
- Fixed disabled, expired, locked, logon hours and password problems
- Shared an HR folder with group permissions
- Blocked Control Panel with Group Policy
- Deployed 7-Zip remotely with Action1

## Troubleshooting
PC01 couldn't reach the domain because its DNS was set to 8.8.8.8. I changed it to the domain controller's address, 192.168.10.10.
