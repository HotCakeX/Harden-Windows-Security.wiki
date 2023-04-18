Git executables are among few poorly written programs that have problem with Mandatory ASLR (Address Space Layout Randomization) Exploit protection feature. When you turn on Mandatory ASLR in Microsoft Defender (which is off by default), those executables fail to run.

The same Git executables are bundled with GitHub desktop app. In order to use Git in Visual Studio Code or use GitHub desktop app, we need to exclude Git executables from Mandatory ASLR and let them bypass it. Executables can be excluded from Mandatory ASLR rebootlessly.

You can use this PowerShell command to automatically add all Git executables bundled with GitHub desktop, to the exclusion for Mandatory ASLR

```powershell
Get-ChildItem -Recurse -Path "C:\Users\UserName\AppData\Local\GitHubDesktop\*\resources\app\git\*.exe" | %{ Set-ProcessMitigation -Name $_.Name -Disable ForceRelocateImages } 
```

Replace `UserName` with your own username