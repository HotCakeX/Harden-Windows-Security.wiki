# Supplemental WDAC Policy considerations


### Verify Policy type
We have to make sure the WDAC policy that we are going to use as a supplemental policy has `PolicyType="Supplemental Policy"` in the `SiPolicy` element of the XML file. If it doesn't, then [we have to use this command](https://learn.microsoft.com/en-us/powershell/module/configci/set-cipolicyidinfo?view=windowsserver2022-ps#example-3-specify-the-base-policy-id-of-a-supplemental-policy) to change it from base policy to supplemental policy of our base policy.



```PowerShell
Set-CIPolicyIdInfo -FilePath ".\Supplemental_Policy.xml" -BasePolicyToSupplementPath ".\Base_Policy.xml"
```

This will also change/create the `<BasePolicyID>GUID</BasePolicyID>` element in the supplemental policy XML file. The GUID will be the `PolicyID` of the base policy specified in the command.

<br>

### Verify Policy Rule options

We have to make sure that the supplemental policy does not contain any policy rule options that only work with a base policy. [This chart shows which ones can be used in a supplemental policy.](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/select-types-of-rules-to-create)

<br>

You can [use this PowerShell code](https://learn.microsoft.com/en-us/powershell/module/configci/set-ruleoption) to automatically make sure non-supplemental policy rule options don't exist in a supplemental policy XML file:

```powershell
$supplementalPolicyPath = ".\Supplemental_Policy.xml"
@(0, 1, 2, 3, 4, 8, 9, 10, 11, 12, 15, 16, 17, 19, 20) | ForEach-Object {
    Set-RuleOption -FilePath $supplementalPolicyPath -Option $_ -Delete
}
```

<br>

A supplemental policy [can only have these policy rule options](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/select-types-of-rules-to-create):

* 5 Enabled:Inherit Default Policy
* 6 Enabled:Unsigned System Integrity Policy (Default)
* 7 Allowed:Debug Policy Augmented
* 13 Enabled:Managed Installer
* 14 Enabled:Intelligent Security Graph Authorization
* 18 Disabled:Runtime FilePath Rule Protection


<br>

### Deny rules in supplemental policy are invalid


Deny rules are ignored in supplemental policies by WDAC. Since supplemental policies are meant to expand what the base policy trusts, only allow rules are supported in supplemental policies.

<br>

# How Deny rules for files and certificates/signers are specified

<br>

## Denied File Rules

First, Block/Deny File rules are specified in `<FileRules>` element which is directly under `<SiPolicy>` element in the XML file. Deny rules are created by having `<Deny ID="ID_DENY_"` at the beginning of their lines, for example:

```XML
<Deny ID="ID_DENY_AGENT64_SHA1" FriendlyName=<Textual Description/Name> Hash=<Hash Numbers> />
```

<br>

Second, there are File Reference rules for each Deny rule that only mentions them by ID, and these are exactly the same as Allow rules because only Rule IDs are mentioned and nothing about the nature of the rule itself. These are located in:

```XML 
<SiPolicy>
    <SigningScenarios>
        <SigningScenario>
            <ProductSigners>
                <FileRulesRef>
                    <FileRuleRef RuleID="<The same ID of the Deny File rule mentioned earlier>" />
                </FileRulesRef>
            </ProductSigners>            
        </SigningScenario>
    </SigningScenarios>
</SiPolicy>
 ```


<br>

## Denied Certificates/Singers

Denied certificates/singers are first mentioned in `<SiPolicy` => `<Signers>` with the following syntax:

```XML
<Signer ID="ID_SIGNER_VERISIGN_2010" Name="VeriSign Class 3 Code Signing 2010 CA">
... Other possible attributes ...
</Signer>
```

Unlike file rules, this first part doesn't specify whether the certificate/singer has to be allowed or blocked by the WDAC policy.


In order to specify whether a certificate/singer should be denied/blocked or allowed, the ID of each signer must be specified in the second part of the XML policy file:

```XML
<SigningScenarios>
    <SigningScenario Value="131" ID="ID_SIGNINGSCENARIO_<Some generic String>" FriendlyName="<Name>">
        <ProductSigners>
            <DeniedSigners>
                <DeniedSigner SignerId="<ID of the Signer mentioned above in the <Signers> section>" />
            </DeniedSigners>
        </ProductSigners>
    </SigningScenario>
</SigningScenarios>
```

<br>

#### [Guidance on Creating WDAC Deny Policies](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/create-wdac-deny-policy)

<br>

# How to verify the status of User-mode and Kernel-mode WDAC on a system:


### Using PowerShell

```PowerShell
Get-CimInstance -ClassName Win32_DeviceGuard -Namespace root\Microsoft\Windows\DeviceGuard | select -Property *codeintegrity* | fl
```

`2` means Enforced, `1` means Audit mode, `0` means Disabled/Not running.


### Using System Information

<image>

* Windows Defender Application Control Policy (Kernel Mode)
* Windows Defender Application Control User Mode Policy (User Mode)


<br>


# Refreshing WDAC Policies

### [Using the built-in CiTool](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/operations/citool-commands)

```PowerShell
CITool --refresh
```

<br>

### Old Method: using [RefreshPolicy(AMD64).exe](https://www.microsoft.com/en-us/download/details.aspx?id=102925)

Using RefreshPolicy(AMD64).exe only works when you add a new policy to the Windows folder, but when you delete a policy from that folder, running RefreshPolicy(AMD64).exe won't make the apps that were previously allowed to run by the policy we just deleted, to be blocked from running again. so after we remove a policy from Windows folder, a system restart is required.

This makes sense because apps that have been previously allowed to run by a policy that we just deleted might be still running in the background or even foreground, so to properly stop them, just running `RefreshPolicy(AMD64).exe` isn't enough and data loss could've occurred if that was the case.


<br>

# About `<SigningScenarios>` node in the WDAC policy XML

It consists of 2 elements:

This one has certificates/singers of kernel mode drivers

```XML
<SigningScenario Value="131" ID="ID_SIGNINGSCENARIO_DRIVERS_1" FriendlyName="Driver Signing Scenarios">
```


While this has certificates/singers of user-mode binaries and files

```XML
<SigningScenario Value="12" ID="ID_SIGNINGSCENARIO_WINDOWS" FriendlyName="User Mode Signing Scenarios">
```

The `Value` and `ID` of them needs to stay the same but the `FriendlyName` can be anything. We can verify this information by examining the WDAC Policy XML [published in here.](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/microsoft-recommended-block-rules)

<br>


# Notes about Microsoft recommended block rules (Driver or user mode)

Deploying Microsoft recommended block rules (Driver or user mode) alone, after removing the allow all rules from them, will cause boot failure.

<br>

##### [How to check the version of Microsoft recommended ***driver*** block rules that are being enforced](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/microsoft-recommended-driver-block-rules)

The version is mentioned in [Code Integrity operational event logs](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/event-id-explanations) with an event ID of `3099` in the General tab.



 

<br>

# Merging policies

`merge-cipolicy` cmdlet [does not include duplicates](https://learn.microsoft.com/en-us/powershell/module/configci/merge-cipolicy?view=windowsserver2022-ps#:~:text=The%20command%20does%20not%20include%20duplicates.%20For%20this%20example%2C%20we%20present%20only%20the%20first%20few%20rules.), whether duplicate rules or rules with duplicate file hashes.
