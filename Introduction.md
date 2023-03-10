# What is Windows Defender Application Control?

Application control is a crucial line of defense for protecting enterprises given today's threat landscape, and it has an inherent advantage over traditional antivirus solutions. Specifically, application control moves away from an application trust model where all applications are assumed trustworthy to one where applications must earn trust in order to run.

<br>

# Windows Defender Application Control (WDAC) wiki posts

* [Introduction](https://github.com/HotCakeX/Harden-Windows-Security/wiki/Introduction)
* [WDAC for Lightly Managed Devices](https://github.com/HotCakeX/Harden-Windows-Security/wiki/WDAC-for-Lightly-Managed-Devices)
* [WDAC for Fully Managed Devices](https://github.com/HotCakeX/Harden-Windows-Security/wiki/WDAC-for-Fully-Managed-Devices)
* [WDAC for Fully Managed Devices (2nd variant)](https://github.com/HotCakeX/Harden-Windows-Security/wiki/WDAC-for-Fully-Managed-Devices-(2nd-variant))
* [WDAC Notes](https://github.com/HotCakeX/Harden-Windows-Security/wiki/WDAC-Notes)
* [How to Create and Deploy a Signed WDAC Policy](https://github.com/HotCakeX/Harden-Windows-Security/wiki/How-to-Create-and-Deploy-a-Signed-WDAC-Policy-(Windows-Defender-Application-Control))

<br>

## Methods we can use to create a WDAC policy

* Using [PowerShell](https://learn.microsoft.com/en-us/powershell/module/configci) (Recommended)
* Using [WDAC Policy Wizard](https://webapp-wdac-wizard.azurewebsites.net/) (PowerShell wrapper for WDAC Cmdlets)
* Manually (by creating and editing the XML file manually in text editor and using the schema
  - You can use the WDAC policy schema definition found at `%windir%\schemas\CodeIntegrity\cipolicy.xsd`

<br>

# Plan for Windows Defender Application Control lifecycle policy management

You need to [read this official document](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/plan-windows-defender-application-control-management) to understand the decisions you need to make to establish the processes for managing and maintaining Windows Defender Application Control (WDAC) policies. The document along with the rest of the official documents mentioned below at the **Resources** section provide everything you need to fully understand and use WDAC policies.

<br>

# WDAC Module

#### I've created a WDAC module that automates a lot of tasks, [you can always find it in here.](https://github.com/HotCakeX/Harden-Windows-Security/blob/main/WDAC-Module.ps1)

### How to use it:

```PowerShell
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/HotCakeX/Harden-Windows-Security/main/WDAC-Module.ps1" -OutFile "WDAC-Module.ps1"
Import-Module .\WDAC-Module.ps1 -Force
New-ConfigWDAC -<Press Tab for auto parameter completion>
```

<br>

### Here is the list of parameters the module supports:

<br>

| Parameter Name  | What it does |
| ------------- | ------------- |
| Get_Recommended_Block_Rules  | Creates a WDAC policy file called `Microsoft recommended block rules.XML` from [the official source](https://github.com/MicrosoftDocs/windows-itpro-docs/blob/public/windows/security/threat-protection/windows-defender-application-control/microsoft-recommended-block-rules.md) for [Microsoft recommended block rules](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/microsoft-recommended-block-rules), with allow all rules removed, no audit mode, uses [strict HVCI](https://learn.microsoft.com/en-us/powershell/module/configci/set-hvcioptions)  |
| Get_Recommended_Driver_Block_Rules  | Creates a WDAC policy file called `Microsoft recommended driver block rules.XML` from [the official source](https://github.com/MicrosoftDocs/windows-itpro-docs/blob/public/windows/security/threat-protection/windows-defender-application-control/microsoft-recommended-driver-block-rules.md) for [Microsoft recommended driver block rules](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/microsoft-recommended-driver-block-rules), with allow all rules removed, no audit mode, uses [strict HVCI](https://learn.microsoft.com/en-us/powershell/module/configci/set-hvcioptions)  |
| Merge_Both_Block_Rules_With_Allow_Microsoft  | Gets the 2 Microsoft recommended block rules, removes their allow all rules and merges them with AllowMicrosoft default policy. The created file is called `AllowMicrosoftPlusBlockRules.XML`. The Policy doesn't have Audit rule option and uses [strict HVCI](https://learn.microsoft.com/en-us/powershell/module/configci/set-hvcioptions)  |
| Install_Latest_Driver_BlockRules  | With the help of PowerShell, uses [the official method](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/microsoft-recommended-driver-block-rules#steps-to-download-and-apply-the-vulnerable-driver-blocklist-binary) to deploy the latest version of Microsoft recommended driver block rules |
| Create_Scheduled_Task_Auto_Driver_BlockRules_Update  | Creates a scheduled task that runs every 7 days to automatically perform the [the official method](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/microsoft-recommended-driver-block-rules#steps-to-download-and-apply-the-vulnerable-driver-blocklist-binary) for updating Microsoft recommended driver block rules |
| Create_WDAC_Policy_From_Audit_Logs  | Creates a WDAC policy using the Audit event logs generated [for a fully managed device](https://github.com/HotCakeX/Harden-Windows-Security/wiki/WDAC-for-Fully-Managed-Devices)  |
| Prep_System_For_MSFT_Only_Audit  | Prepares the system for generating Audit event logs [for a fully managed device](https://github.com/HotCakeX/Harden-Windows-Security/wiki/WDAC-for-Fully-Managed-Devices)  |
| Create_Lightly_Managed_WDAC_Policy  | Creates a WDAC policy for a [Lightly managed system](https://github.com/HotCakeX/Harden-Windows-Security/wiki/WDAC-for-Lightly-Managed-Devices). Outputs a file called `SignedAndReputable.xml`   |
| Deploy_Lightly_Managed_WDAC_Policy  | Creates a WDAC policy for a [Lightly managed system](https://github.com/HotCakeX/Harden-Windows-Security/wiki/WDAC-for-Lightly-Managed-Devices). Outputs a file called `SignedAndReputable.xml`, converts it to `.cip` policy binary file deploys it by copying it to `C:\Windows\System32\CodeIntegrity\CiPolicies\Active`  |


<br>

# WDAC usage levels

There are many ways you can utilize WDAC features and here they are sorted by the level of restriction and protection they provide; From top (having the least restriction and protection) to bottom (having the most restriction and protection).

1. Use Microsoft recommended driver block rules.
   - **No user action required**. Starting with Windows 11 2022 update, the vulnerable driver blocklist is enabled by default for all devices, using HVCI or Memory Integrity.
   - [The built-in driver blocklist is updated with each new major release of Windows, typically 1-2 times per year.](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/microsoft-recommended-driver-block-rules)

2. Update Microsoft recommended driver block rules **outside of the twice a year schedule.**
   - The drivers block list itself [is updated more frequently](https://github.com/MicrosoftDocs/windows-itpro-docs/commits/public/windows/security/threat-protection/windows-defender-application-control/microsoft-recommended-driver-block-rules.md) than twice a year schedule, [use my WDAC Module to download and apply them regularly and ***automatically***.](https://github.com/HotCakeX/Harden-Windows-Security/wiki/Fast-and-Automatic-Microsoft-Recommended-Driver-Block-Rules-updates)
3. Use Microsoft recommended block rules PLUS Recommended driver block rules
   - [The WDAC XML policy content is provided here](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/microsoft-recommended-block-rules), copy them, create a new XML file and paste the content in it and save it. [Reset its policy ID and convert it to multiple policy format](https://learn.microsoft.com/en-us/powershell/module/configci/set-cipolicyidinfo?view=windowsserver2022-ps#-resetpolicyid). [Convert it to `.cip` policy binary](https://docs.microsoft.com/en-us/powershell/module/configci/convertfrom-cipolicy) and then [deploy it](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/operations/citool-commands). Keep it up to date by regularly repeating this.
4. Create WDAC policy for **Lightly managed devices**
   - [Microsoft's guide: Create a WDAC policy for lightly managed devices](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/create-wdac-policy-for-lightly-managed-devices)
   - [My guide: WDAC for Lightly Managed Devices](https://github.com/HotCakeX/Harden-Windows-Security/wiki/WDAC-for-Lightly-Managed-Devices)
5. Use [Smart App Control](https://support.microsoft.com/en-us/topic/what-is-smart-app-control-285ea03d-fa88-4d56-882e-6698afdb7003)
   - It's just a toggle in Windows Security under App & Browser control. It uses a special kind of WDAC policy that provides more protection than a lightly managed workstation but less protection than a fully managed workstation.
   - It uses both of Microsoft's recommended block rules.
6. Create WDAC policy for **Fully managed devices**
   - This one [provides 100% protection against any threats from any sources when cryptographically signed](https://github.com/HotCakeX/Harden-Windows-Security/wiki/How-to-Create-and-Deploy-a-Signed-WDAC-Policy-(Windows-Defender-Application-Control)) and deployed. It also requires maintenance depending on what type of device it's deployed on.
   - [Microsoft's guide: Create a WDAC policy for fully managed devices](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/create-wdac-policy-for-fully-managed-devices)
   - [Microsoft's guide: Create a WDAC policy for fixed-workload devices (reference computer)](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/create-initial-default-policy)
   - [Microsoft's guide: Use audit events to create WDAC policy rules](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/audit-windows-defender-application-control-policies)
   - [My guide: WDAC for Fully Managed Devices](https://github.com/HotCakeX/Harden-Windows-Security/wiki/WDAC-for-Fully-Managed-Devices)
   - [My guide: WDAC for Fully Managed Devices (2nd variant)](https://github.com/HotCakeX/Harden-Windows-Security/wiki/WDAC-for-Fully-Managed-Devices-(2nd-variant))

<br>

# Resources

*There are a lot more WDAC resources and cmdlets available on Microsoft's websites.*

### Cmdlets

* [New-CIPolicy](https://learn.microsoft.com/en-us/powershell/module/configci/new-cipolicy)
* [New-CIPolicyRule](https://learn.microsoft.com/en-us/powershell/module/configci/new-cipolicyrule)
* [Merge-CIPolicy](https://learn.microsoft.com/en-us/powershell/module/configci/merge-cipolicy)
* [Set-RuleOption](https://learn.microsoft.com/en-us/powershell/module/configci/set-ruleoption)
* [Set-CIPolicyIdInfo](https://learn.microsoft.com/en-us/powershell/module/configci/set-cipolicyidinfo)

### Documents

* [Application Control for Windows](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/windows-defender-application-control)
* [Understand Windows Defender Application Control policy design decisions](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/understand-windows-defender-application-control-policy-design-decisions)
* [Deploying Windows Defender Application Control (WDAC) policies](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/windows-defender-application-control-deployment-guide)
* [Use multiple Windows Defender Application Control Policies](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/deploy-multiple-windows-defender-application-control-policies)
* [Use audit events to create WDAC policy rules](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/audit-windows-defender-application-control-policies)
* [Merge Windows Defender Application Control (WDAC) policies](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/merge-windows-defender-application-control-policies)
* [Understand Windows Defender Application Control (WDAC) policy rules and file rules](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/select-types-of-rules-to-create#windows-defender-application-control-policy-rules)
* [Testing and Debugging AppId Tagging Policies](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/appidtagging/debugging-operational-guide-appid-tagging-policies)
* [Editing existing base and supplemental WDAC policies with the Wizard](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/wdac-wizard-editing-policy)
* [Creating a new Supplemental Policy with the Wizard](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/wdac-wizard-create-supplemental-policy)
* [Generate Windows Defender Application Control (WDAC) policies Online](https://schneegans.de/windows/wdac-policy-generator/)
* [Windows Defender Application Control (WDAC) example base policies](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/example-wdac-base-policies)
* [Configure the Application Identity service](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/applocker/configure-the-application-identity-service)
* [Microsoft recommended driver block rules](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/microsoft-recommended-driver-block-rules)
* [Microsoft recommended block rules](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/microsoft-recommended-block-rules)
* [Create a WDAC policy using a reference computer (for fixed-workload devices)](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/create-initial-default-policy)
* [Create a WDAC policy for fully managed devices](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/create-wdac-policy-for-fully-managed-devices)
* [Create a WDAC policy for lightly managed devices](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/create-wdac-policy-for-lightly-managed-devices)
* [Guidance on Creating WDAC Deny Policies](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/create-wdac-deny-policy)
* [Hypervisor-protected Code Integrity enablement](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/oem-hvci-enablement)
