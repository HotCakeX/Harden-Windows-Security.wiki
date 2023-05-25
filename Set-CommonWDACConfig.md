# Set-CommonWDACConfig available parameters

<br>

![image](https://raw.githubusercontent.com/HotCakeX/Harden-Windows-Security/main/images/Wiki%20APNGs/Set-CommonWDACConfig.apng)

```powershell
Set-CommonWDACConfig [[-SignedPolicyPath] <string>] [[-UnsignedPolicyPath] <string>] [[-SignToolPath] <string>]
[[-CertCN] <string>] [[-CertPath] <string>] [-DeleteUserConfig] [-Open]
```

<br>

Use this cmdlet to store the values for common and frequently used parameters so that you won't have to specify them again every time.

All of the applicable cmdlets of the module automatically check the User Configuration file for any available input, if you don't specify values for their parameters.

<br>

## An example

Instead of specifying all of the parameters for `Edit-SignedWDACConfig` cmdlet like this:

```powershell
Edit-SignedWDACConfig -AllowNewApps -SuppPolicyName "App 1" -CertPath "Path To Certificate.cer" -PolicyPaths "Path To Policy.xml" -CertCN "Certificate Common Name"
```

You can just run this

```powershell
Edit-SignedWDACConfig -AllowNewApps -SuppPolicyName "App 1"
```

If correct and valid values for the missing parameters exist in User Configuration file, the cmdlet will automatically detect and use them seamlessly.

<br>

### Has 7 optional parameter

* `-SignedPolicyPath <String>`: Path to the xml file of a Signed policy.

* `-UnSignedPolicyPath <String>`: Path to the xml file of an Unsigned policy.

* `-SignToolPath`: Path to the SignTool executable.

* `-CertCN`: Common Name of an installed certificate.

* `-CertPath`: Path to a certificate `.cer` file.

* `-DeleteUserConfig`: Deletes the `.WDACConfig` folder in User directory and everything in it.

* `-Open`: Opens the Configuration Json file with the default viewer.

<br>
