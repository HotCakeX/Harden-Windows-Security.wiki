# Target Scenario: Fully managed devices (2nd variant)

<br>

* This page helps you create and deploy a WDAC policy for fully managed devices by extracting 3rd party applications' installers and creating allow rules for them. [***There are more ways to do this.***](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/create-wdac-policy-for-fully-managed-devices) Devices can either be centrally managed via MDM, Intune etc. or they can be home devices, devices that are private and don't belong to any organization, or the computer of someone that you want to keep 100% safe and secure [so that even the device's owner can't willingly or forcefully compromise themselves,](https://github.com/HotCakeX/Harden-Windows-Security/wiki/How-to-Create-and-Deploy-a-Signed-WDAC-Policy-(Windows-Defender-Application-Control)) the possibilities are endless.

* Since this scenario includes using explicit Allow rules for files and certificates/singers, there is no need to use/include [Microsoft recommended driver block rules](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/microsoft-recommended-driver-block-rules) or [Microsoft recommended block rules](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/microsoft-recommended-block-rules), because anything not allowed by the policies we are going to make are automatically denied/blocked.

* Always test and deploy your WDAC policy in Audit mode first to make sure it works correctly, before deploying the Signed version of it.

<br>

# Prepare the application installers and create WDAC policy for them

Create a folder somewhere, call it for example `installers` and copy the installer files of the non-Microsoft applications/programs to it.

Using [NanaZip](https://www.microsoft.com/store/productId/9N8G7TSCL18R) ([GitHub page](https://github.com/M2Team/NanaZip)), select all of the installers, right-click on them => `Nanazip` => `Extract to "*\"`. If any file conflict is detected during the extraction process, choose `Auto rename`.

In the file explorer's search bar, type `.7z`, if you find any files with that extension, extract them. Do the same for `.zip` files.

Assuming the `installers` folder is located in `C:\` drive, run this PowerShell command:

```PowerShell
New-CIPolicy -FilePath .\Policy_LeafCertificate_FallBack_SignedVersion_FileName_FilePublisher_Hash.xml -ScanPath "C:\installers" -Level LeafCertificate -Fallback SignedVersion, FileName, FilePublisher, Hash -UserPEs -MultiplePolicyFormat -UserWriteablePaths
```

It can take anywhere between few seconds to few minutes depending on the number of installers and extracted files the cmdlet needs to scan.

<br>

# Merge the application installers policy with AllowMicrosoft policy

Copy the `AllowMicrosoft.xml` example policy located in `%OSDrive%\Windows\schemas\CodeIntegrity\ExamplePolicies\AllowMicrosoft.xml`, to another location.

<br>

Run this [PowerShell comand to merge](https://learn.microsoft.com/en-us/powershell/module/configci/merge-cipolicy) it with the policy file we created for application installers:

```PowerShell
Merge-CIPolicy -PolicyPaths <Path to AllowMicrosoft.xml policy file>, <Path to Policy_LeafCertificate_FallBack_SignedVersion_FileName_FilePublisher_Hash.xml policy file> -OutputFilePath .\FinalPolicy.xml
```

<br>

> Make sure `AllowMicrosoft.xml` [is mentioned first.](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/merge-windows-defender-application-control-policies) so that the merged policy will inherit its info.

<br>

[Reset both the PolicyID and BasePolicyID values](https://learn.microsoft.com/en-us/powershell/module/configci/set-cipolicyidinfo#-resetpolicyid) of it and also convert it to multi-policy format.

```PowerShell
Set-CiPolicyIdInfo -FilePath <Path to FinalPolicy.xml policy file> -ResetPolicyID
```

<br>

Set these [policy rule options](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/select-types-of-rules-to-create#table-1-windows-defender-application-control-policy---policy-rule-options) for the final policy:

```PowerShell
@(0, 2, 6, 11, 12, 16, 17, 18, 19, 20) | ForEach-Object { Set-RuleOption -FilePath <Path to FinalPolicy.xml policy file> -Option $_ }
```

<br>

Delete the following policy rule options from the final policy:

```PowerShell
@(1, 3, 4, 5, 7, 8, 9, 10, 13, 14, 15) | ForEach-Object { Set-RuleOption -FilePath <Path to FinalPolicy.xml policy file> -Option $_ -Delete }
```

<br>

[Set the hypervisor Code Integrity option for the final merged policy to `Strict`](https://learn.microsoft.com/en-us/powershell/module/configci/set-hvcioptions)

```PowerShell
Set-HVCIOptions -Strict -FilePath <Path to FinalPolicy.xml policy file>
```

<br>

# Time to cryptographically Sign your WDAC Policy

[Refer to this page to see how to Sign and deploy the WDAC policy file you created.](https://github.com/HotCakeX/Harden-Windows-Security/wiki/How-to-Create-and-Deploy-a-Signed-WDAC-Policy-(Windows-Defender-Application-Control))

<br>

# Maintenance

If you want to add trust for more programs to your WDAC policy, you can repeat the previous steps and then 1) either merge the new policy with the one you are currently using 2) or deploy it as a supplemental policy for the base policy that you are using.
