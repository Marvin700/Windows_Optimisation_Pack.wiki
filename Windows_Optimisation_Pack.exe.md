powershell -command Invoke-WebRequest 'https://github.com/Marvin700/Windows-Optimisation-Pack/archive/refs/heads/main.zip' <BR>
-OutFile .\Windows_Optimisation_Pack-main.zip <BR>
powershell -command Expand-Archive '.\Windows_Optimisation_Pack-main.zip' ./ <BR>
powershell -command Remove-Item -Path C:\Windows_Optimisation_Pack -Force -Recurse <BR>
powershell -command Move-Item -Path .\Windows_Optimisation_Pack-main\ -Destination C:\Windows_Optimisation_Pack"\ <BR>
powershell -command Remove-Item .\Windows_Optimisation_Pack-main.zip <BR>
powershell -command Remove-Item C:\Windows_Optimisation_Pack\Windows_Optimisation_Pack.exe <BR>
Powershell.exe -executionpolicy remotesigned -File "C:\Windows_Optimisation_Pack\_Files\install.ps1" <BR>