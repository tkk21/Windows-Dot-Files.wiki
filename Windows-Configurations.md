# Settings
## Taskbar
- Replace Command Prompt with Windows PowerShell in the menu when I right-click the start button or press Windows key+X
- Show taskbar buttons on: "Taskbar where window is open"

# File Explorer
## Folder Options (View > Options)
- Open File Explorer to: "This PC"
- Uncheck "Show recently used files in Quick access" and "Show frequently used folders in Quick access"
## Downloads Properties
### Location
- Change location to a HDD based path

# PowerShell
Run as admin
```powershell
Set-ExecutionPolicy RemoteSigned
Install-Module psreadline
```
## Remove unnecessary programs
```powershell
Get-AppxPackage *photo* | remove-AppxPackage
```

# Group Policy
User Configuration/AdministrativeTemplates/Start Menu and Taskbar/Remove Logoff on the Start Menu: Enabled

This is so that the hotkey win+x,u,i (sign out) is disabled as pressing win+x,i (open powershell) can sometimes press it

# Windows Features
- Hyper-V
- Windows Subsystem for Linux

# Join Domain
1. Change DNS to point to domain controller
2. Join Domain
