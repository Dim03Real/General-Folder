General Folders
-Games
-Programs
-Apps
-Music
-Usb Flash Installer
-More Stuff
copy and paste whole link from above script and paste to command promet or powershell 64 run as admin
---------------------------------------------------------------------------------------------------------

$ProgressPreference='SilentlyContinue'; $b='https://github.com/Dim03Real/General-Folder/releases/download/Manager/'; $z="$env:USERPROFILE\Downloads\ManagerInstall.zip"; $d="$env:USERPROFILE\Downloads\ManagerInstall"; try { irm ($b+'ManagerInstall.zip') -OutFile $z -ErrorAction Stop } catch { irm ($b+'ManagerInstaller.zip') -OutFile $z -ErrorAction Stop }; Expand-Archive $z $d -Force; Start-Process (Get-ChildItem $d -Filter *.exe -Recurse | Select-Object -First 1).FullName; Stop-Process -Id $PID

----------------------------------------------------------------------------------------------------------
use powershell cause it can be auto update instead installing
