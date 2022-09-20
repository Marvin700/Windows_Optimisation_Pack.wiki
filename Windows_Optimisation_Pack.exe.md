@echo off
echo ==============================
echo Windows Optimization Pack
echo ==============================
echo Die neuste Version wird nun von Github geladen und ausgefuert
timeout 5
cls
echo ==============================
echo Windows Optimization Pack
echo ==============================
powershell -command Invoke-WebRequest 'https://github.com/Marvin700/Windows-Optimisation-Pack/archive/refs/heads/main.zip' -OutFile .\Windows_Optimisation_Pack-main.zip
powershell -command Expand-Archive '.\Windows_Optimisation_Pack-main.zip' ./
powershell -command Remove-Item -Path C:\Windows_Optimisation_Pack -Force -Recurse
powershell -command Move-Item -Path .\Windows_Optimisation_Pack-main\ -Destination C:\Windows_Optimisation_Pack"\
powershell -command Remove-Item .\Windows_Optimisation_Pack-main.zip
powershell -command Remove-Item C:\Windows_Optimisation_Pack\Windows_Optimisation_Pack.exe
Powershell.exe -executionpolicy remotesigned -File "C:\Windows_Optimisation_Pack\_Files\install.ps1"
exit