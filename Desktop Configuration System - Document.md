# Desktop Configuration System - Documentation

**Last Updated:** October 2025  
**Compatible:** Windows 10 Pro, Windows 11 Pro

## 📋 Table of Contents

1. [Overview](#1-overview)
2. [How It Works](#2-how-it-works)
3. [Prerequisites](#3-prerequisites)
4. [Installation Steps](#4-installation-steps)
5. [Configuration Parameters](#5-configuration-parameters)
6. [Post-Installation](#6-post-installation)
7. [Registry Changes Documentation](#7-registry-changes-documentation)
8. [Logs and Troubleshooting](#8-logs-and-troubleshooting)
9. [Rollback/Uninstall Steps](#9-rollbackuninstall-steps)

---

## 1. Overview

This automated desktop configuration system enforces corporate standards across Windows workstations. The system runs automatically at every user logon to maintain consistent settings, even if users attempt to modify them.

### 🎯 What It Configures

- ✅ Desktop wallpaper and lock screen (enforced)
- ✅ Company screensaver with timeout and password protection
- ✅ Chrome as default web browser (HTTP/HTTPS protocols + .htm/.html/.pdf files)
- ✅ Chrome homepage (company website)
- ✅ Outlook as default email client (mailto: protocol)
- ✅ Taskbar application pins (Chrome, Word, Excel, Teams, Planner)
- ✅ Edge browser removal from taskbar

### ✨ Key Features

- ✅ **Enforces settings every logon** - User changes are automatically reverted
- ✅ **No admin rights required** - Runs for standard users
- ✅ **Fast execution** - Completes in under 30 seconds
- ✅ **Complete audit trail** - All changes logged with CSV export
- ✅ **Local image storage** - No network dependencies

---

## 2. How It Works

### 🚀 Deployment Architecture

#### **INSTALLATION PHASE** (One-time, Administrator Required)
Prepare deployment folder with images:
deployment-folder/
├── Deploy.bat
├── DesktopConfig.ps1
├── wallpaper.jpg ← Add your images
├── lockscreen.jpg ← Add your images
└── screensaver.jpg ← Add your images

Run Deploy.bat as Administrator
↓

Deploy.bat creates C:\Scripts\ and C:\Scripts\Images
↓

Deploy.bat copies:

DesktopConfig.ps1 → C:\Scripts\

wallpaper.jpg → C:\Scripts\Images\

lockscreen.jpg → C:\Scripts\Images\

screensaver.jpg → C:\Scripts\Images
↓

Script disables UCPD (registry modification)
↓

Script creates scheduled task
↓

⚠️ RESTART COMPUTER (mandatory)

text

#### **ENFORCEMENT PHASE** (Every User Logon - Automatic)
User logs in (standard account)
↓

Scheduled task triggers (hidden, highest privilege)
↓

Script runs configuration (no idempotency check)
↓

All settings applied/enforced (15-30 seconds)
✓ Wallpaper reset
✓ Lock screen reset
✓ Screensaver enforced
✓ Chrome defaults enforced
✓ Chrome homepage set
✓ Outlook default email
✓ Taskbar pins restored
↓

Explorer restarts (applies taskbar changes)
↓

Changes logged to CSV and text log
↓

User sees corporate desktop

⚠️ UCPD REMAINS DISABLED (allows enforcement)

text

---

## 3. Prerequisites

### 🖥️ System Requirements

- Windows 10 Pro or Windows 11 Pro
- PowerShell 5.1+ (pre-installed)
- Administrator access (installation only)
- Minimum 10 MB free disk space

### 📦 Required Applications

- Google Chrome (installed)
- Microsoft Office 2013/2016/2019/2021/365
- Microsoft Teams (optional)

### 📁 Required Files Before Installation
deployment-folder/
├── Deploy.bat # Deployment script
├── DesktopConfig.ps1 # Main PowerShell script
├── wallpaper.jpg # ⚠️ MUST ADD - Company wallpaper
├── lockscreen.jpg # ⚠️ MUST ADD - Company lock screen
└── screensaver.jpg # ⚠️ MUST ADD - Company screensaver

text

### ⚠️ CRITICAL: Image Requirements

**You MUST add the three image files to the deployment folder BEFORE running Deploy.bat.**

| Image Type | Format | Resolution | File Size |
|------------|--------|------------|-----------|
| Wallpaper | JPEG (recommended) or PNG | 1920x1080 or higher (16:9) | Under 5MB |
| Lock Screen | JPEG (recommended) or PNG | 1920x1080 or higher | Under 5MB |
| Screensaver | JPEG (recommended) or PNG | Any resolution | Under 5MB |

---

## 4. Installation Steps

### Step 1: Prepare Deployment Package

1. Create deployment folder (e.g., `C:\Temp\DesktopDeploy\`)
2. Copy these files to the folder:
   - `Deploy.bat`
   - `DesktopConfig.ps1`

3. **⚠️ ADD YOUR IMAGE FILES:**
   - `wallpaper.jpg` - Your company wallpaper
   - `lockscreen.jpg` - Your company lock screen image  
   - `screensaver.jpg` - Your company screensaver image

4. Verify all 5 files are present:
   ```cmd
   Dir C:\Temp\DesktopDeploy\
   
   Should show:
   - Deploy.bat
   - DesktopConfig.ps1
   - wallpaper.jpg          ← Must exist
   - lockscreen.jpg         ← Must exist
   - screensaver.jpg        ← Must exist
Step 2: Customize Configuration (Optional)
Edit DesktopConfig.ps1 if you need to change:

Chrome homepage URL (default: https://www.google.com)

Screensaver timeout (default: 600 seconds = 10 minutes)

Office paths (if different version)

Step 3: Run Installation
Right-click Deploy.bat

Select "Run as administrator"

Deployment script will:

Create C:\Scripts\ and C:\Scripts\Images\

Copy PowerShell script to C:\Scripts\

Copy images to C:\Scripts\Images\

Disable UCPD service

Create scheduled task

Step 4: ⚠️ RESTART COMPUTER (Mandatory)
You MUST restart after installation.

Why restart is required:

UCPD is a kernel-level driver

Service changes require system restart

Without restart, browser/email settings will fail

Step 5: Verify Installation
After restart:

powershell
# Check scheduled task exists
Get-ScheduledTask -TaskName "DesktopConfiguration"

# Check script files exist
Test-Path "C:\Scripts\DesktopConfig.ps1"
Test-Path "C:\Scripts\Images\wallpaper.jpg"
Test-Path "C:\Scripts\Images\lockscreen.jpg"
Test-Path "C:\Scripts\Images\screensaver.jpg"

# Check UCPD is disabled
Get-Service UCPD
# Should show: Status=Stopped, StartType=Disabled
Step 6: Test Configuration
Log off current session

Log in as standard user (non-admin)

Wait 30 seconds

Verify settings applied:

Wallpaper changed

Lock screen updated (press Windows+L)

Chrome is default browser

Chrome opens to company homepage

Taskbar has corporate pins

5. Configuration Parameters
File: DesktopConfig.ps1 (Lines 46-70)

🖼️ Image Paths (Fixed - Do Not Change)
Parameter	Value	Purpose
WallpaperPath	C:\Scripts\Images\wallpaper.jpg	Desktop wallpaper (enforced every logon)
LockScreenPath	C:\Scripts\Images\lockscreen.jpg	Lock screen image (enforced every logon)
ScreensaverPath	C:\Scripts\Images\screensaver.jpg	Screensaver image folder
⚠️ Do NOT change these paths - Deploy.bat copies images here automatically.

⚙️ Customizable Settings
Parameter	Default	Options	Purpose
ScreensaverTimeout	600	300=5min, 600=10min, 900=15min	Idle time before screensaver
ScreensaverPasswordRequired	$true	$true, $false	Require password after screensaver
ChromeHomepage	https://www.google.com	Any URL	Chrome startup page and homepage
📱 Application Paths (Usually Don't Need Changes)
Parameter	Default Path	Purpose
ChromePath	C:\Program Files\Google\Chrome\Application\chrome.exe	Chrome browser location
OutlookPath	C:\Program Files\Microsoft Office\root\Office16\OUTLOOK.EXE	Outlook location
WordPath	C:\Program Files\Microsoft Office\root\Office16\WINWORD.EXE	Word for taskbar pin
ExcelPath	C:\Program Files\Microsoft Office\root\Office16\EXCEL.EXE	Excel for taskbar pin
TeamsPath	%LOCALAPPDATA%\Microsoft\WindowsApps\ms-teams.exe	Teams for taskbar pin
Note: For Office 2013, change Office16 to Office15 in all Office paths.

6. Post-Installation
🚀 What Happens After Installation
Immediate (After Restart):

UCPD disabled (allows configuration)

Scheduled task ready

Images stored locally

System ready for enforcement

At Every User Logon:

Script runs automatically (hidden)

Settings applied/enforced within 30 seconds

User changes reverted automatically

Desktop appears with corporate standards

🔒 Enforcement Behavior
User Action	System Response
User changes wallpaper	Reset at next logon
User changes Chrome default	Reset at next logon
User changes homepage	Reset at next logon
User removes taskbar pins	Restored at next logon
User changes screensaver	Reset at next logon
Settings are enforced EVERY logon - no marker file prevents re-execution.

🔧 Manual UCPD Re-enable (Optional)
If your security policy requires UCPD enabled after initial configuration:

powershell
# Run as Administrator
Set-Service -Name UCPD -StartupType Automatic
Enable-ScheduledTask -TaskName "\Microsoft\Windows\AppxDeploymentClient\UCPD velocity"

# Restart required
Restart-Computer
⚠️ WARNING: Re-enabling UCPD will break enforcement at next logon. Browser/email defaults will no longer be enforced. Only re-enable if you want one-time configuration instead of continuous enforcement.

7. Registry Changes Documentation
🔧 Registry Keys Modified
1. Lock Screen (System-Wide)
Path	Value	Type	Purpose
HKLM:\SOFTWARE\...\PersonalizationCSP	LockScreenImagePath	String	Sets lock screen image path
2. Screensaver (Per-User)
Path	Value	Type	New Value
HKCU:\Control Panel\Desktop	ScreenSaveActive	String	1
HKCU:\Control Panel\Desktop	ScreenSaveTimeOut	String	600
HKCU:\Control Panel\Desktop	SCRNSAVE.EXE	String	PhotoScreensaver.scr
HKCU:\Control Panel\Desktop	ScreenSaverIsSecure	String	1
HKCU:\...\Photo Viewer\...\Screensaver	EncryptedPIDL	String	Base64 image path
3. Chrome Default Browser (Per-User, All Profiles)
Path	Value	Type	Purpose
HKU\<SID>\...\UrlAssociations\http\UserChoice	Hash	String	Windows validation hash
HKU\<SID>\...\UrlAssociations\http\UserChoice	ProgId	String	ChromeHTML
HKU\<SID>\...\UrlAssociations\https\UserChoice	Hash	String	Windows validation hash
HKU\<SID>\...\UrlAssociations\https\UserChoice	ProgId	String	ChromeHTML
4. Chrome File Associations (.htm, .html, .pdf)
Path	Value	Type	Purpose
HKU\<SID>\...\FileExts\.htm\UserChoice	Hash	String	Windows validation hash
HKU\<SID>\...\FileExts\.htm\UserChoice	ProgId	String	ChromeHTML
HKU\<SID>\...\FileExts\.html\UserChoice	Hash	String	Windows validation hash
HKU\<SID>\...\FileExts\.html\UserChoice	ProgId	String	ChromeHTML
HKU\<SID>\...\FileExts\.pdf\UserChoice	Hash	String	Windows validation hash
HKU\<SID>\...\FileExts\.pdf\UserChoice	ProgId	String	ChromeHTML
5. Chrome Homepage (Per-User, JSON File)
Location: C:\Users\[username]\AppData\Local\Google\Chrome\User Data\[Profile]\Preferences

Modified JSON properties:

homepage = Your company URL

homepage_is_newtabpage = false

browser.show_home_button = true

session.restore_on_startup = 4

session.startup_urls = [Your company URL]

6. Outlook Default Email (Per-User)
Path	Value	Type	Purpose
HKU\<SID>\...\UrlAssociations\mailto\UserChoice	Hash	String	Windows validation hash
HKU\<SID>\...\UrlAssociations\mailto\UserChoice	ProgId	String	Outlook.URL.mailto.15
7. UCPD Service (Installation Only)
Path	Value	Type	Old→New	Purpose
HKLM:\SYSTEM\...\Services\UCPD	Start	DWord	2→4	Disables UCPD permanently
8. Logs and Troubleshooting
📊 Log File Locations
Log Type	Location
Main Log	C:\Users\[username]\AppData\Local\Temp\DesktopConfig.log
Registry Changes CSV	C:\Users\[username]\AppData\Local\Temp\DesktopConfig_RegistryChanges_YYYYMMDD_HHMMSS.csv
📋 CSV Columns
Column	Description
Timestamp	When change occurred
Action	PATH_CREATED, CREATED, MODIFIED
RegistryPath	Full registry path
ValueName	Registry value name
OldValue	Previous value (for MODIFIED)
NewValue	New value set
ValueType	String, DWord, etc.
🛠️ Common Issues
Issue 1: Images Not Found
Symptoms: Log shows "Wallpaper file not found"
Cause: Images not copied to C:\Scripts\Images\
Solution:

powershell
# Check if images exist
Test-Path "C:\Scripts\Images\wallpaper.jpg"
Test-Path "C:\Scripts\Images\lockscreen.jpg"
Test-Path "C:\Scripts\Images\screensaver.jpg"

# If missing, copy manually:
Copy-Item "C:\Source\wallpaper.jpg" -Destination "C:\Scripts\Images\"
Copy-Item "C:\Source\lockscreen.jpg" -Destination "C:\Scripts\Images\"
Copy-Item "C:\Source\screensaver.jpg" -Destination "C:\Scripts\Images\"
Issue 2: Chrome Homepage Not Setting
Symptoms: Chrome opens to different page
Cause: Chrome was running when script executed
Solution: Log off and back on (Chrome must be closed for Preferences file modification)

Issue 3: Settings Not Enforced
Symptoms: User changes persist
Cause: Scheduled task not running
Solution:

powershell
# Check task status
Get-ScheduledTask -TaskName "DesktopConfiguration"

# Check task history
Get-ScheduledTask -TaskName "DesktopConfiguration" | Get-ScheduledTaskInfo

# Run manually for testing
C:\Scripts\DesktopConfig.ps1 -Configure
🔍 Manual Testing
powershell
# View main log
notepad C:\Users\$env:USERNAME\AppData\Local\Temp\DesktopConfig.log

# View registry changes
$csv = Get-ChildItem "$env:TEMP\DesktopConfig_RegistryChanges_*.csv" | 
       Sort-Object LastWriteTime -Descending | 
       Select-Object -First 1
& $csv.FullName

# Test configuration manually
C:\Scripts\DesktopConfig.ps1 -Configure
9. Rollback/Uninstall Steps
🔄 Complete Removal
Step 1: Remove Scheduled Task
powershell
# Open PowerShell as Administrator
Unregister-ScheduledTask -TaskName "DesktopConfiguration" -Confirm:$false
Step 2: Re-enable UCPD (Optional)
powershell
Set-Service -Name UCPD -StartupType Automatic
Enable-ScheduledTask -TaskName "\Microsoft\Windows\AppxDeploymentClient\UCPD velocity"

# Restart required
Restart-Computer
Step 3: Remove Script Files
powershell
Remove-Item -Path "C:\Scripts" -Recurse -Force
Step 4: Verify Removal
powershell
# Check task removed
Get-ScheduledTask -TaskName "DesktopConfiguration" -ErrorAction SilentlyContinue
# Should return nothing

# Check UCPD status
Get-Service UCPD
# If re-enabled: Status=Running, StartType=Automatic

# Check files removed
Test-Path "C:\Scripts"
# Should return False
🔧 Reset User Settings (Optional)
powershell
# Reset default browser manually
Start-Process ms-settings:defaultapps

# Reset wallpaper to Windows default
# (User can change via Settings > Personalization > Background)
📋 Summary Checklist
✅ Before Installation
Prepare deployment folder

Add Deploy.bat and DesktopConfig.ps1

⚠️ ADD wallpaper.jpg (1920x1080 JPEG recommended)

⚠️ ADD lockscreen.jpg (1920x1080 JPEG recommended)

⚠️ ADD screensaver.jpg (Any resolution JPEG)

Verify all 5 files present

Customize Chrome homepage URL if needed (optional)

Backup Windows Registry

✅ During Installation
Run Deploy.bat as Administrator

Wait for completion

⚠️ RESTART COMPUTER

✅ After Installation
Verify scheduled task created

Verify images copied to C:\Scripts\Images\

Verify UCPD disabled

Test with standard user account

Check logs for errors

Verify settings enforced

✅ Ongoing
Settings enforced every logon automatically

Review logs periodically

Monitor for issues

Keep image files in C:\Scripts\Images\

Note: UCPD remains disabled permanently to allow enforcement at every logon. This is intentional and required for the enforcement feature to work. Re-enabling UCPD will break the enforcement functionality.

End of Documentation
