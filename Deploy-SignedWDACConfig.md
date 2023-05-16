# Deploy-SignedWDACConfig available parameters

<br>

### [Signs and Deploys a WDAC policy](https://github.com/HotCakeX/Harden-Windows-Security/wiki/How-to-Create-and-Deploy-a-Signed-WDAC-Policy-Windows-Defender-Application-Control)

![image](https://github.com/HotCakeX/Harden-Windows-Security/raw/main/images/Wiki%20APNGs/Deploy-SignedWDACConfig.apng)

```powershell
Deploy-SignedWDACConfig -CertPath <String> -PolicyPaths <String[]> -CertCN <String> [-SignToolPath <String>]
```

<br>

### Requires 3 mandatory parameters

* `-CertPath <String>`: Path to the certificate `.cer` file. Supports tab completion by showing only `.cer` files.

* `-PolicyPaths <String[]>`: Accepts multiple policies; it can Sign and Deploy multiple policies at the same time. Supports tab completion by showing only `.xml` files with **Base Policy** Type.

* `CertCN <String>`: Common name of the certificate - Supports argument completion so you don't have to manually enter the Certificate's CN, just make sure the `-CertPath` is specified and the certificate is installed in the personal store of the user certificates, then press TAB to auto complete the name. You can however enter it manually if you want to.

### Has 1 optional parameter

* `-SignToolPath <String>`: Supports tab completion by showing only `.exe` files.

### You can use it in 2 different ways

1. If [Windows SDK](https://developer.microsoft.com/en-us/windows/downloads/windows-sdk/) Signing Tools for Desktop Apps components is installed in the default location `C:\Program Files (x86)\Windows Kits`, then `-SignToolPath <String>` parameter isn't necessary.

2. If Windows SDK Signing Tools for Desktop Apps components is not installed in the default location or you want to manually browse for the `signtool.exe`, then make sure you use the `-SignToolPath <String>` parameter.

<br>
