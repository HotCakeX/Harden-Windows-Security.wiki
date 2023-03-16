# Target Scenario: Lightly managed devices

1. Create [Signed and Reputable WDAC](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/use-windows-defender-application-control-with-intelligent-security-graph#security-considerations-with-the-isg-option) Base policy to provide trust for Windows and Microsoft signed programs and components, and to allow apps with Known Good state.
   - For the PowerShell method, we will create our own `Signed and Reputable WDAC Policy` based off `AllowMicrosoft` policy template.

2. Merge [Microsoft recommended block rules](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/microsoft-recommended-block-rules) with the base policy from step 1.
   - We don't merge [Microsoft recommended ***driver*** block rules](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/microsoft-recommended-driver-block-rules) because it is already enabled by default. The official update schedule is at least twice a year, however, [you can set it to be automatically updated more regularly](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/microsoft-recommended-driver-block-rules#steps-to-download-and-apply-the-vulnerable-driver-blocklist-binary).

3. After performing the previous steps, you can test the configuration and deployment with your personal programs or in case of enterprises, business programs and if necessary, create additional policies to allow trust for programs that are essential for your workflow but are blocked/denied. The policy that you will create for those programs can either be merged with the ISG supplemental policy from step 3 or be deployed as a supplemental policy of the Base policy.

<br>

**Choose ***one*** of the 3 methods below**

<br>

## Method 1: Using the PowerShell Module `New-ConfigWDAC` (Recommended)

[Module Info](https://github.com/HotCakeX/Harden-Windows-Security/wiki/New-ConfigWDAC)

### Get the module ready

```PowerShell
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/HotCakeX/Harden-Windows-Security/main/New-ConfigWDAC/New-ConfigWDAC.ps1" -OutFile "New-ConfigWDAC.ps1"
Import-Module .\New-ConfigWDAC.ps1 -Force
```

### Create the SignedAndReputable WDAC policy

```PowerShell
New-ConfigWDAC -Make_Lightly_Managed_Policy
```

### Create + Deploy the SignedAndReputable WDAC policy on the system

```PowerShell
New-ConfigWDAC -Deploy_Lightly_Managed_Policy
```

<br>

## Method 2: Using PowerShell (Manual)

1. Copy the `AllowMicrosoft.xml` example policy from `"C:\Windows\schemas\CodeIntegrity\ExamplePolicies\AllowMicrosoft.xml"` to a different location.

2. Use the command below to **add** the following [policy rule options](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/select-types-of-rules-to-create#table-1-windows-defender-application-control-policy---policy-rule-options) to it

| Rule Number  | Rule Option |
| ------------- | ------------- |
| 0    | Enabled:UMCI |
| 2     | Required:WHQL  |
| 11  | Disabled:Script Enforcement (**Use this only if you are going to use PowerShell on the system**) |
| 12  | Required:Enforce Store Applications |
| 14  | Enabled:Intelligent Security Graph Authorization |
| 15  | Enabled:Invalidate EAs on Reboot |
| 16  | Enabled:Update Policy No Reboot |
| 17  | Enabled:Allow Supplemental Policies |
| 19  | Enabled:Dynamic Code Security |
| 20  | Enabled:Revoked Expired As Unsigned |

```powershell
$AllowMicrosoftPolicyPath = <Path to AllowMicrosoft.xml>
@(0, 2, 11, 12, 14, 15, 16, 17, 19, 20) | ForEach-Object { Set-RuleOption -FilePath $AllowMicrosoftPolicyPath -Option $_ }
```

<h2><br></h2>

3. Use the command below to **remove** the following [policy rule options](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/select-types-of-rules-to-create#table-1-windows-defender-application-control-policy---policy-rule-options) from it

| Rule Number  | Rule Option |
| ------------- | ------------- |
| 1  | Enabled:Boot Menu Protection  |
| 3  | Enabled:Audit Mode (Default)  |
| 4  | Disabled:Flight Signing  |
| 5  | Enabled:Inherit Default Policy  |
| 6  | Enabled:Unsigned System Integrity Policy (Default)  |
| 7  | Allowed:Debug Policy Augmented  |
| 8  | Required:EV Signers  |
| 9  | Enabled:Advanced Boot Options Menu  |
| 10  | Enabled:Boot Audit on Failure  |
| 13  | Enabled:Managed Installer  |
| 18  | Disabled:Runtime FilePath Rule Protection  |

```powershell
$AllowMicrosoftPolicyPath = <Path to AllowMicrosoft.xml>
@(1, 3, 4, 5, 6, 7, 8, 9, 10, 13, 18) | ForEach-Object { Set-RuleOption -FilePath $AllowMicrosoftPolicyPath -Option $_ -Delete }
```

<br>

4. Reset both the PolicyID and BasePolicyID values and also convert it to multi-policy format.

```PowerShell
Set-CiPolicyIdInfo -FilePath $AllowMicrosoftPolicyPath -ResetPolicyID
```

<br>

5. Merge [Microsoft Recommended Block rules](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/microsoft-recommended-block-rules) (allow all file rules and audit mode removed), with the Base policy we made earlier, using this command:

```PowerShell
Merge-CIPolicy -PolicyPaths .\AllowMicrosoft.xml, '.\Microsoft recommended block rules.XML' -OutputFilePath .\SignedAndReputable.xml
```

> `.\AllowMicrosoft.xml` [is mentioned first,](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/merge-windows-defender-application-control-policies) so that the merged policy will inherit its info.

<br>

6. [Set the hypervisor Code Integrity option for the final merged policy to `Strict`](https://learn.microsoft.com/en-us/powershell/module/configci/set-hvcioptions)

```PowerShell
Set-HVCIOptions -Strict -FilePath <Path to Merged.xml>
```

<br>

7. You can test it at this point by deploying it, or go to the next step to sign it for the final deployment.

### Time to cryptographically Sign your WDAC Policy

[Refer to this page to see how to Sign and deploy the WDAC policy file you created](https://github.com/HotCakeX/Harden-Windows-Security/wiki/How-to-Create-and-Deploy-a-Signed-WDAC-Policy-(Windows-Defender-Application-Control)).

<br>

## (Method 3): Using WDAC Policy Wizard (Alternative)

[Download and use](https://webapp-wdac-wizard.azurewebsites.net/) WDAC Policy Wizard. It provides GUI for creating and managing WDAC policy files and makes everything easy. It was created by the Microsoft WDAC feature team as part of an ongoing effort to provide enhancing tooling for professionals leveraging WDAC technologies. It also comes in `.MSIX` format which is awesome.

Launch WDAC Policy Wizard app, select Policy Creator, confirm the Policy type is "Multiple Policy Format" and it's set to create a "Base Policy".

> [Multiple Policy format]((https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/deploy-multiple-windows-defender-application-control-policies)) produces `.cip` binary files while Single policy format produces `.p7b` binary files.

In the "Select a Base Template for the policy" section, [there are 3 modes and there are clear descriptions]((https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/example-wdac-base-policies)) for each of them. We're going to use "Signed and Reputable Mode". After selection, browse for a directory to save the policy and the binary file.

In the "Configure Policy Template" section, there are many options, [you can find detailed explanation for each of them here.](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/select-types-of-rules-to-create#table-1-windows-defender-application-control-policy---policy-rule-options)

Going to use these options:

![image](https://user-images.githubusercontent.com/118815227/221377110-bf01bda1-5265-4e02-9f9f-effc319d9c9d.png)

<br>

In the next section, check the box next to this option:

- [x] Merge with Recommended User Mode Block Rules

[*Read more about the logic behind this and Microsoft recommended block rules*](https://github.com/HotCakeX/Harden-Windows-Security/wiki/WDAC-Notes#about-microsoft-recommended-block-rules)

Select Next and create the policy and `.cip` binary file.

<br>

You can test it at this point by deploying it, or go to the next step to sign it for the final deployment.

### Time to cryptographically Sign your WDAC Policy

[Refer to this page to see how to Sign and deploy the WDAC policy file you created](https://github.com/HotCakeX/Harden-Windows-Security/wiki/How-to-Create-and-Deploy-a-Signed-WDAC-Policy-(Windows-Defender-Application-Control)).

<br>

## Prepare the system for ISG

In order for ISG to work properly, we need to [run this command](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/use-windows-defender-application-control-with-intelligent-security-graph#enable-the-necessary-services-to-allow-wdac-to-use-the-isg-correctly-on-the-client) in an elevated PowerShell console:

```PowerShell
appidtel start
```

*As noted in the Microsoft document, this step isn't required for WDAC policies deployed over MDM, as the CSP will enable the necessary components. This step is also not required when the ISG is configured using Configuration Manager's WDAC integration.*

[Also run this command](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/applocker/configure-the-application-identity-service) to set the `Application Identity` (`AppIDSvc`) service startup to automatic. It's a protected service so can't be disabled or modified using Services snap-in.

```PowerShell
sc.exe config appidsvc start= auto
```

<br>

## Create supplemental policies to allow more programs

### [Use `New-ConfigWDAC` module to create supplemental policy](New-ConfigWDAC):

```PowerShell
New-ConfigWDAC -Make_SupplementalPolicy -ScanLocation <Path to directory for scan> -BasePolicyPath <Path to base policy> -SuppPolicyName <custom name> -DeploySuppPolicy <$True/$False>
```

<br>

[You can use WDAC Policy Wizard](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/wdac-wizard-create-supplemental-policy) or PowerShell cmdlets to create supplemental policies.

Using PowerShell, you can [use a command like this](https://learn.microsoft.com/en-us/powershell/module/configci/new-cipolicy) that is thorough enough to include any type of files regardless of where they are located or whether or not the files have digital signature.

```PowerShell
New-CIPolicy -FilePath .\SupplementalPolicy.xml -ScanPath 'C:\Folder' -Level PcaCertificate -Fallback FilePublisher, Publisher, SignedVersion, FileName, Hash -UserPEs -MultiplePolicyFormat -UserWriteablePaths
```

<br>

Then you have to reset both the PolicyID and BasePolicyID values and also convert it to multi-policy format.

```PowerShell
Set-CiPolicyIdInfo -FilePath <Path to Supplemental.XML> -ResetPolicyID
```

<br>

Once you do that, you have to [use this cmdlet](https://learn.microsoft.com/en-us/powershell/module/configci/set-cipolicyidinfo#example-3-specify-the-base-policy-id-of-a-supplemental-policy) to specify the base policy ID of the supplemental policy.

```powershell
Set-CIPolicyIdInfo -FilePath ".\Supplemental_Policy.xml" -BasePolicyToSupplementPath ".\Base_Policy.xml"
```

<br>

Deploy the WDAC Policy by copying it to the `C:\Windows\System32\CodeIntegrity\CiPolicies\Active` folder or [use this command](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/operations/citool-commands): (as Admin)

```PowerShell
CITool --update-policy "Path To Policy\{PolicyGUID}.cip"
```

<br>

Since we are using the policy rule option `16 - Enabled:Update Policy No Reboot` in the Base policy, we can use [this command](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/operations/citool-commands) to refresh WDAC policies and apply the new supplemental policiy without the need for reboot.

```PowerShell
CITool --refresh
```

<br>

### Signing

[Sign](https://github.com/HotCakeX/Harden-Windows-Security/wiki/How-to-Create-and-Deploy-a-Signed-WDAC-Policy-(Windows-Defender-Application-Control)) the Supplemental policy if the base policy is also signed.

<br>

## Security Considerations

One of the differences between using **ISG in a WDAC policy** vs using **Smart App Control** (which also use ISG) is that WDAC policy + ISG rule option passes along reputation from app installers to the binaries they write to disk, it can over-authorize files in some cases. For example, if the installer launches the app upon completion, any files the app writes during that first run will also be allowed.

Smart App Control however doesn't do this, it will trust the installer file itself if it's trustworthy and subsequently checks the trustworthiness of any binaries the installer tries to use and write to the disk, if any of those binaries or components can't be verified or are malicious, they get blocked.

Explained more in here:

* [Security considerations with the ISG option](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/use-windows-defender-application-control-with-intelligent-security-graph#security-considerations-with-the-isg-option)
* [Smart app control has blocked part of this app](https://support.microsoft.com/en-us/topic/smart-app-control-has-blocked-part-of-this-app-0729fff1-48bf-4b25-aa97-632fe55ccca2)
