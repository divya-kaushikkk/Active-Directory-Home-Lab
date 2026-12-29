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

## Screenshots

### Account disabled
![Account disabled](screenshots/01-account-disabled.png)

### Logon hours restriction
![Logon hours](screenshots/02-logon-hours.png)

### Account expired
![Account expired](screenshots/03-account-expired.png)

### Wrong password
![Wrong password](screenshots/04-wrong-password.png)

### Account locked out
![Account locked](screenshots/05-account-locked.png)

### 7-Zip deployed with Action1
![7-Zip](screenshots/06-7zip-deployed.png)

### HR shared folder
![Shared folder](screenshots/07-shared-folder.png)

### Control Panel blocked by Group Policy
![Group Policy](screenshots/08-GPO-control-panel.png)
