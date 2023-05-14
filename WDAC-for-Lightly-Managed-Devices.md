# Target Scenario: Lightly managed devices

1. Create [Signed and Reputable WDAC](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/use-windows-defender-application-control-with-intelligent-security-graph#security-considerations-with-the-isg-option) Base policy to provide trust for Windows and Microsoft signed programs and components, and to allow apps with known Good state using [Intelligent Security Graph Authorization](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/use-windows-defender-application-control-with-intelligent-security-graph).
   - The module creates ***Signed and Reputable WDAC Policy*** based on [AllowMicrosoft policy template](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/example-wdac-base-policies) with ***ISG*** related [rule options.](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/select-types-of-rules-to-create#table-1-windows-defender-application-control-policy---policy-rule-options)

2. Merge [Microsoft recommended block rules](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/microsoft-recommended-block-rules) with the base policy from step 1.
   - We don't merge [Microsoft recommended ***driver*** block rules](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/microsoft-recommended-driver-block-rules) because it is already enabled by default. The official update schedule is at least twice a year, however, [you can set it to be automatically updated more regularly](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/microsoft-recommended-driver-block-rules#steps-to-download-and-apply-the-vulnerable-driver-blocklist-binary).

3. After performing the previous steps, you can test the configuration and deployment with your personal programs or in case of enterprises, business programs and if necessary, create supplemental policies to allow trust for programs that are essential for your workflow but are blocked/denied by the base policy.

**Choose ***one*** of the 2 methods below**

```mermaid
flowchart TD
    A(Deploy WDAC base policy with ISG) -->B(Start using your apps)
    B --> C(Did your app run without problem?)
    C -->|Yes| D[Awesome]
    C -->|No| E[Create a Supplemental policy for it]    
```

## Method 1: Using the PowerShell Module [WDACConfig](https://github.com/HotCakeX/Harden-Windows-Security/wiki/WDACConfig#new-wdacconfig--makelightpolicy) (Recommended)

### Create the SignedAndReputable WDAC policy

```powershell
New-WDACConfig -MakeLightPolicy
```

### Create + Deploy the SignedAndReputable WDAC policy on the system

```powershell
New-WDACConfig -MakeLightPolicy -Deployit
```

<br>

## Method 2: Using WDAC Policy Wizard (Alternative)

[Download and use](https://webapp-wdac-wizard.azurewebsites.net/) WDAC Policy Wizard. It provides GUI for creating and managing WDAC policy files and makes everything easy. It was created by the Microsoft WDAC feature team as part of an ongoing effort to provide enhancing tooling for professionals leveraging WDAC technologies. It also comes in `.MSIX` format which is awesome.

Launch WDAC Policy Wizard app, select Policy Creator, confirm the Policy type is "Multiple Policy Format" and it's set to create a "Base Policy".

> [Multiple Policy format](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/deploy-multiple-windows-defender-application-control-policies) produces `.cip` binary files while Single policy format produces `.p7b` binary files.

In the "Select a Base Template for the policy" section, [there are 3 modes and there are clear descriptions](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/example-wdac-base-policies) for each of them. We're going to use "Signed and Reputable Mode". After selection, browse for a directory to save the policy and the binary file.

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

[Refer to this page to see how to Sign and deploy the WDAC policy file you created](https://github.com/HotCakeX/Harden-Windows-Security/wiki/How-to-Create-and-Deploy-a-Signed-WDAC-Policy-Windows-Defender-Application-Control).

<br>

## Prepare the system for ISG

***Not needed if you used the PowerShell module because it performs these tasks automatically.***

In order for ISG to work properly, we need to [run this command](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/use-windows-defender-application-control-with-intelligent-security-graph#enable-the-necessary-services-to-allow-wdac-to-use-the-isg-correctly-on-the-client) in an elevated PowerShell console:

```powershell
appidtel start
```

*As noted in the Microsoft document, this step isn't required for WDAC policies deployed over MDM, as the CSP will enable the necessary components. This step is also not required when the ISG is configured using Configuration Manager's WDAC integration.*

[Also run this command](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/applocker/configure-the-application-identity-service) to set the `Application Identity` (`AppIDSvc`) service startup to automatic. It's a protected service so can't be disabled or modified using Services snap-in.

```powershell
sc.exe config appidsvc start= auto
```

<br>

## Create supplemental policies to allow more programs

Use [`WDACConfig`](https://github.com/HotCakeX/Harden-Windows-Security/wiki/WDACConfig) module to create supplemental policy

```powershell
New-WDACConfig -MakeSupplementalPolicy -ScanLocation <String> -SuppPolicyName <String> -PolicyPath <String> -Deployit -Levels <String> -Fallbacks <String[]>
```

[**Parameter info**](https://github.com/HotCakeX/Harden-Windows-Security/wiki/WDACConfig#new-wdacconfig--makesupplementalpolicy)

<br>

[You can use WDAC Policy Wizard](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/wdac-wizard-create-supplemental-policy) to create supplemental policies too.

### Signing

[Sign](https://github.com/HotCakeX/Harden-Windows-Security/wiki/How-to-Create-and-Deploy-a-Signed-WDAC-Policy-Windows-Defender-Application-Control) the Supplemental policy if the base policy is also signed.

<br>

## Security Considerations

One of the differences between using **ISG in a WDAC policy** vs using **Smart App Control** (which also use ISG) is that WDAC policy + ISG rule option passes along reputation from app installers to the binaries they write to disk, it can over-authorize files in some cases. For example, if the installer launches the app upon completion, any files the app writes during that first run will also be allowed.

Smart App Control however doesn't do this, it will trust the installer file itself if it's trustworthy and subsequently checks the trustworthiness of any binaries the installer tries to use and write to the disk, if any of those binaries or components can't be verified or are malicious, they get blocked.

Explained more in here:

* [Security considerations with the ISG option](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/use-windows-defender-application-control-with-intelligent-security-graph#security-considerations-with-the-isg-option)
* [Smart app control has blocked part of this app](https://support.microsoft.com/en-us/topic/smart-app-control-has-blocked-part-of-this-app-0729fff1-48bf-4b25-aa97-632fe55ccca2)
