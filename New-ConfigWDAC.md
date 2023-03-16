# `New-ConfigWDAC` (Windows Defender Application Control) Module

 I've created a WDAC module called `New-ConfigWDAC` that automates a lot of tasks, [you can always find it on GitHub](https://github.com/HotCakeX/Harden-Windows-Security/blob/main/New-ConfigWDAC/New-ConfigWDAC.ps1) and [PowerShell Gallery](https://www.powershellgallery.com/packages/New-ConfigWDAC).

* ___[Requires PowerShell 7.3.3 and above](https://github.com/PowerShell/PowerShell/releases)___

<br>

## How to use it

### Using PowerShell Gallery's source (recommended)

```PowerShell
Install-Module -Name New-ConfigWDAC -Force
New-ConfigWDAC -<Press Tab for auto parameter completion>
```

### Using GitHub repository's source

```PowerShell
Set-ExecutionPolicy Bypass -Scope Process -Force
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/HotCakeX/Harden-Windows-Security/main/New-ConfigWDAC/New-ConfigWDAC.ps1" -OutFile "New-ConfigWDAC.ps1"
Import-Module .\New-ConfigWDAC.ps1 -Force
New-ConfigWDAC -<Press Tab for auto parameter completion>
```

<br>

## Here is the list of parameters the module supports

### -Get_Recommended_Block_Rules

Creates a WDAC policy file called `Microsoft recommended block rules.XML` from [the official source](https://github.com/MicrosoftDocs/windows-itpro-docs/blob/public/windows/security/threat-protection/windows-defender-application-control/microsoft-recommended-block-rules.md) for [Microsoft recommended block rules](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/microsoft-recommended-block-rules), with allow all rules removed, no audit mode, uses [strict HVCI](https://learn.microsoft.com/en-us/powershell/module/configci/set-hvcioptions)

<h2><br></h2>

### -Get_Recommended_Driver_Block_Rules

Creates a WDAC policy file called `Microsoft recommended driver block rules.XML` from [the official source](https://github.com/MicrosoftDocs/windows-itpro-docs/blob/public/windows/security/threat-protection/windows-defender-application-control/microsoft-recommended-driver-block-rules.md) for [Microsoft recommended driver block rules](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/microsoft-recommended-driver-block-rules), with allow all rules removed, no audit mode, uses [strict HVCI](https://learn.microsoft.com/en-us/powershell/module/configci/set-hvcioptions)

<h2><br></h2>

### -MakeAllowMicrosoft_With_RecBlockRules

Gets the Microsoft recommended block rules, removes its allow all rules and merges it with AllowMicrosoft default policy. The created file is called `AllowMicrosoftPlusBlockRules.XML`. The Policy doesn't have Audit rule option and uses [strict HVCI](https://learn.microsoft.com/en-us/powershell/module/configci/set-hvcioptions), it uses the following rule options:

<br>

| Rule number | Rule option |
| ------------- | ------------- |
| 0 | Enabled:UMCI |
| 2 | Required:WHQL |
| 5 | Enabled:Inherit Default Policy |
| 6 | Enabled:Unsigned System Integrity Policy |
| 9 | Enabled:Advanced Boot Options Menu |
| 11 | Disabled:Script Enforcement |
| 12 | Required:Enforce Store Applications |
| 16 | Enabled:Update Policy No Reboot |
| 17 | Enabled:Allow Supplemental Policies |
| 19 | Enabled:Dynamic Code Security |
| 20 | Enabled:Revoked Expired As Unsigned |

<h2><br></h2>

### -Deploy_AllowMicrosoft_With_Rec_BlockRules

Deploys the AllowMicrosoftPlusBlockRules policy.

<h2><br></h2>

### -Deploy_Latest_Driver_BlockRules

With the help of PowerShell, uses [the official method](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/microsoft-recommended-driver-block-rules#steps-to-download-and-apply-the-vulnerable-driver-blocklist-binary) to deploy the latest version of Microsoft recommended driver block rules.

<h2><br></h2>

### -Make_Scheduled_Task_Auto_Driver_BlockRules_Update

Creates a scheduled task that runs every 7 days to automatically perform the [the official method](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/microsoft-recommended-driver-block-rules#steps-to-download-and-apply-the-vulnerable-driver-blocklist-binary) for updating Microsoft recommended driver block rules.

<h2><br></h2>

### -MakePolicy_From_AuditLogs

Creates a WDAC policy using the Audit event logs generated [for a fully managed device](https://github.com/HotCakeX/Harden-Windows-Security/wiki/WDAC-for-Fully-Managed-Devices).

<h2><br></h2>

### -Prep_System_For_MSFT_Only_Audit

Prepares the system for generating Audit event logs [for a fully managed device](https://github.com/HotCakeX/Harden-Windows-Security/wiki/WDAC-for-Fully-Managed-Devices),

<h2><br></h2>

### -Make_Lightly_Managed_Policy

Creates a WDAC policy for a [Lightly managed system](https://github.com/HotCakeX/Harden-Windows-Security/wiki/WDAC-for-Lightly-Managed-Devices). Outputs a file called `SignedAndReputable.xml`

<h2><br></h2>

### -Deploy_Lightly_Managed_Policy

Creates a WDAC policy for a [Lightly managed system](https://github.com/HotCakeX/Harden-Windows-Security/wiki/WDAC-for-Lightly-Managed-Devices). Outputs a file called `SignedAndReputable.xml`, converts it to `.cip` policy binary file and deploys it by copying it to `C:\Windows\System32\CodeIntegrity\CiPolicies\Active`.

<h2><br></h2>

### -Sign_Deploy_Policy

[Signs and Deploys a WDAC policy](https://github.com/HotCakeX/Harden-Windows-Security/wiki/How-to-Create-and-Deploy-a-Signed-WDAC-Policy-(Windows-Defender-Application-Control)) - Needs 4 mandatory arguments:

* `$WDACPolicyPath`(String)
* `$CertPath`(String)
* `$CertCN`(String)
* `$IsSupplemental`(Boolean - $True/$False)

and Accepts 1 optional argument:

* `$SignToolExePath`(String)

Used to sign and deploy a WDAC policy.

| Parameter | description |
| ------------- | ------------- |
| (Mandatory) WDACPolicyPath  | Path to the WDAC Policy XML file that you want to deploy |
| (Mandatory) CertPath | Path to the `.cer` certificate that you want to use to sign the WDAC policy |
| (Mandatory) CertCN  | The installed certificate's common name |
| (Optional) SignToolExePath  | Specify the path to `signtool.exe` if it's not available in the default location |

<br>

#### You can use it in 2 different ways

1. If Windows SDK Signing Tools for Desktop Apps components is installed in the default location `C:\Program Files (x86)\Windows Kits`

```PowerShell
New-ConfigWDAC -Sign_Policy -WDACPolicyPath <Path To WDAC Policy XML> -CertPath <Path to certificate .cer file > -CertCN <common name of the Installed Certificates>
```

<br>

2. If Windows SDK Signing Tools for Desktop Apps components is not installed in the default location or you want to manually browse for the `signtool.exe`.

```PowerShell
New-ConfigWDAC -Sign_Policy -WDACPolicyPath <Path To WDAC Policy XML> -CertPath <Path to certificate .cer file > -CertCN <common name of the Installed Certificates> -SignToolExePath <Path to signtool.exe>
```

<br>

All of the arguments must be type string, so enclose them in single or double quotes, __unless__ you intend to supply the values for each parameter separately like this (works even if the values include spaces):

```PowerShell
PS C:\Users\Admin\Desktop> New-ConfigWDAC -Sign_Policy

cmdlet New-ConfigWDAC at command pipeline position 1
Supply values for the following parameters:
WDACPolicyPath: C:\Users\Admin\Desktop\test Signing\AllowMicrosoftPlusBlockRules.XML
CertPath: C:\Users\Admin\Desktop\test Signing\Certificate.cer
CertCN: WDACSigning
```

<h2><br></h2>

### -Make_SupplementalPolicy

Create a supplementary policy - Needs 4 mandatory arguments:

* `ScanLocation`(String)
* `BasePolicyPath`(String)
* `SuppPolicyName`(String) - Choose a custom name for your Supplemental policy.
* `DeploySuppPolicy`(Boolean - $True/$False) - enter $True if you want to deploy it right away, enter $false if you want to deploy it manually.
