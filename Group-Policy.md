# Microsoft Security Compliance Toolkit

[Official link to download Microsoft Security Compliance Toolkit](https://www.microsoft.com/en-us/download/details.aspx?id=55319)

[Microsoft Security Compliance Toolkit 1.0 - How to use](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-security-configuration-framework/security-compliance-toolkit-10)

This set of tools allows enterprise security administrators to download, analyze, test, edit and store Microsoft-recommended security configuration baselines for Windows and other Microsoft products, while comparing them against **other security configurations**.



Microsoft Security Compliance Toolkit includes multiple files and useful programs, here are the 3 main components that are important to us and are used in this script.

1. <a href="#Microsoft-Security-Baseline">Microsoft Security Baseline</a>
2. <a href="#LGPO">LGPO</a>
3. <a href="#Policy-Analyzer">Policy Analyzer</a>




<br>



# Microsoft Security Baseline


Microsoft is dedicated to providing its customers with secure operating systems, such as Windows and Windows Server, and secure apps, such as Microsoft 365 apps for enterprise and Microsoft Edge. In addition to the security assurance of its products, Microsoft also enables you to have fine control over your environments by providing various configuration capabilities.

Even though Windows and Windows Server are designed to be secure out-of-the-box, many organizations still want more granular control over their security configurations. 
[Continue reading more in the Microsoft website](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-security-configuration-framework/windows-security-baselines)



When you unzip the Microsoft Security Baseline file, you will find this folder structure:

1. **Documentation**##  - contains PDF and Excel files describing the differences between the previous baseline release and the new settings that were added. contains the default `policyrules` file, which is used with the Security Compliance Toolkit, you can view it using Policy Analyzer program.
2. **GP Reports** - contains reports in HTML format, describes the GPO settings that can be applied for each category
3. **GPOs** – contains GPO objects for different scenarios, these are the actual policies that will be applied
4. **Scripts** - contains multiple PowerShell scripts for different scenarios and helps us easily import GPO settings to our system. the most important PowerShell script here is `Baseline-LocalInstall.ps1`
5. **Templates** – contains additional Group Policy Object templates that are not available by default on Windows, such as `MSS-legacy.admx`, these are in `ADMX` and `ADML` formats. they will be copied to `C:\Windows\PolicyDefinitions`, where they belong, so that the new Security Baselines GPOs can be interpreted.




<br>
<br>



# LGPO

Quoting from the PDF file supplied by LGPO:

> LGPO.exe is a command-line utility that is designed to help automate management of Local Group 
> Policy. It can import and apply settings from Registry Policy (Registry.pol) files, security templates, 
> Advanced Auditing backup files, as well as from formatted “LGPO text” files and Policy Analyzer 
> “.PolicyRules” XML files. It can export local policy to a GPO backup. It can export the contents of a 
> Registry Policy file to the “LGPO text” format that can then be edited, and can build a Registry Policy file 
> from an LGPO text file. (The syntax for LGPO text files is described later in this document.)
>
>
>
> LGPO.exe has four command-line forms: for importing and applying settings to local policy – including to 
> Multiple Local Group Policy Objects (MLGPO)1
> ; for creating a GPO backup; for parsing a Registry Policy 
> file and outputting “LGPO” text; for producing a Registry Policy file from an LGPO text file.
>
>
>
> All output is written to LGPO.exe’s standard output, and all diagnostic and error information is written 
> to its standard error. Both can be redirected to files using standard command shell operations. To 
> support batch file use, LGPO.exe’s exit code is 0 on success and non-zero on any error.

<br>


`LGPO` is the most crucial program for our workflow, it is part of the Security Compliance Toolkit (SCT)

<br>

[What is the Local Group Policy Object (LGPO) tool?](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-security-configuration-framework/security-compliance-toolkit-10#what-is-the-local-group-policy-object-lgpo-tool)

[LGPO.exe - Local Group Policy Object Utility](https://techcommunity.microsoft.com/t5/microsoft-security-baselines/lgpo-exe-local-group-policy-object-utility-v1-0/ba-p/701045)

<br>

#### How to manually back up Group Policy Objects from a system using LGPO.exe


Use this command to back up the currently set local group policies to drive `C`

```PowerShell

.\LGPO.exe /b C:

```
<br>

#### How to Import Group Policy Objects from a backup, created using LGPO.exe, to the local system



```PowerShell


.\LGPO.exe /g 'Path to the backup'

# example:

.\LGPO.exe /g 'C:\{841474E6-33EC-418C-B884-EA0F7C8195DB}'

```


#### How to Import only the settings from a Registry Policy file into Computer (Machine) Configuration
_(This only contains everything in Computer (Machine) Configuration -> Administrative Templates)_

[Registry Policy File Format](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/policy/registry-policy-file-format)

```PowerShell

# Example command
.\LGPO.exe /m ".\GPOX\DomainSysvol\GPO\Machine\registry.pol"

```

#### How to Import only the Security policies file into Computer (Machine) Configuration
_(This only contains everything in Computer (Machine) Configuration -> Windows Settings => Security Settings => everything in the subfolders except for the [Advanced Audit Policy Configuration](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/secpol-advanced-security-audit-policy-settings))_

[Security policy settings](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/security-policy-settings)

```PowerShell

# Example command
.\LGPO.exe /s ".\GPOX\DomainSysvol\GPO\Machine\microsoft\windows nt\SecEdit\GptTmpl.inf"

```



<br>
<br>



# Policy Analyzer

Quoting from the PDF file supplied by Policy Analyzer:

> Policy Analyzer is a lightweight utility for analyzing and comparing sets of Group Policy Objects (GPOs). It 
> can highlight when a set of Group Policies has redundant settings or internal inconsistencies and can 
> highlight the differences between versions or sets of Group Policies. It can also compare one or more 
> GPOs against local effective state. You can export all its findings to a Microsoft Excel spreadsheet.
> Policy Analyzer lets you treat a set of GPOs as a single unit, and represents all settings in one or more 
> GPOs in a single “.PolicyRules” XML file. You can also use .PolicyRules files with LGPO.exe v3.0 to apply 
> those GPOs to a computer’s local policy, instead of having to copy GPO backups around.


<br>

[What is the Policy Analyzer tool?](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-security-configuration-framework/security-compliance-toolkit-10#what-is-the-policy-analyzer-tool)

[Policy Analyzer Tool](https://techcommunity.microsoft.com/t5/microsoft-security-baselines/new-tool-policy-analyzer/ba-p/701049)


### About Compare to Effective State

In Policy Analyzer, there is an option called `Compare to Effective State`. Quoting from the PDF file that ships with Policy Analyzer program regarding that option:


> Enable one or more of the Policy Rule sets’ checkboxes and click “Compare to Effective State” to compare the selected baselines against the local computer’s current configured state. The operation will require UAC elevation if any of the selected baselines include security template or advanced auditing settings that require elevation to retrieve.
>
> The Policy Viewer will show the combined settings from all the selected Policy Rule sets in one column under the heading “Baseline(s),” and the corresponding current settings on the local computer and the logged-on user in a separate column under the heading “Effective state.”
>
> The effective state settings are also saved to a new .PolicyRules file with a name combining “EffectiveState_,” the current computer name, and the current date and time in the format “yyyyMMdd- HHmmss.” For example, “EffectiveState_WKS51279_20200210-183947.PolicyRules.”


<br>









# How is Group Policy used in this PowerShell script?


1. The PowerShell script downloads the official Microsoft Security Baselines from Microsoft servers and applies them to the system.
2. It then downloads Group Policies from this GitHub repository, which represent the configurations explained in the main Readme page, and applies them to the system, on top of Microsoft Security Baselines, so where there is a conflict of policy, Hardening script will replace the configurations set by Microsoft Security Baselines.
3. The script proceeds with applying the rest of the configurations (as explained in the main Readme page) to the system. these configurations aren't available in Group Policy or can only be applied using PowerShell.

<br>


# How is Security Baseline X created and maintained?

### How I created it for the first time

1. Installed the newest available Windows build on a fresh Hyper-V VM.
2. After installation is done and I log into Windows, I create a standard checkpoint of that state of the VM.
3. Opened Group Policy editor and started applying security measures described in the Readme page.
4. Once I was done, I used `LGPO.exe /b C:` to backup Group Policies of the system by creating a full GPO.


### How I maintain it
1. As long as the VM is still using the latest available build of Windows, I use the standard checkpoint I had created to revert the VM back to that new state. If there is a newer build of Windows available, I delete that old VM, download the new Windows ISO file from Microsoft servers, then I create a fresh Hyper-V VM using it.
2. I Copy the GPO backup I had created using `LGPO.exe /b C:` command, from my host OS to the VM, then I use `LGPO.exe /g C:` to import all of the policies to the system.
3. At this point, I can continue working on Group Policies, change anything that is needed, and once I'm done, I create a full backup of Group Policies of the system using `LGPO.exe /b C:` command.
4. Then I copy the backup files back to the host OS, replace them with the old backups.
5. I rename the new backup folder to `Security-Baselines-X` and create a zip file named `Security-Baselines-X.zip`. Finally, I upload it to [this GitHub repository](https://github.com/HotCakeX/Harden-Windows-Security/blob/main/GroupPolicy/Security-Baselines-X.zip) so that it can be used by the PowerShell script that we run.


<br>





***




### We can use Policy Analyzer for verification and comparison.


#### To verify the settings are applied correctly by this script:

1. Use folder options in Control Panel or File Explorer to show hidden files and folder.

2. Open Policy Analyzer program, Navigate to Add -> File -> Add files from GPO(s)... -> Browser for this folder "C:\Windows\System32\GroupPolicy", Select the folder -> Import -> save the Policy Rules file in `\Documents\PolicyAnalyzer\`

3. Back at the main window, use View/Compare button to view applied Group Policies. the result that you will see is all of the Group Policies that are applied to your system.


Another way to verify the applied Group Policies is to perform the 3 tasks above, what it will give you is the Policy Rules file which is generated from Group Policy state after applying either the Microsoft Security Baseline, Security-Baselines-X, or both. If we take this policy rules file to a different machine where we just clean installed Windows and use Policy Analyzer to compare it to the Effective State of the system, we will see what Group Policy settings have changed as the result of applying those group policies.

<br>

Note: At first, when we clean install Windows, the Group Policy folder `C:\Windows\System32\GroupPolicy` is empty, it will get populated with empty folders and a 1kb file that contains only 1 word, when we first open the local Group Policy editor. It will get more populated with actual policies once we start modifying any group policies.


<br>


***


#### How to verify `security-baselines-x.zip` file and 100% trust it?


1. Download [the `security-baselines-x.zip` file](https://github.com/HotCakeX/Harden-Windows-Security/raw/main/GroupPolicy/Security-Baselines-X.zip), extract it.
2. Open Policy Analyzer program, Navigate to Add -> File -> Add files from GPO(s)... -> Browser for the folder that was extracted from the `security-baselines-x.zip` file -> Select the folder -> Import -> save the Policy Rules file in `\Documents\PolicyAnalyzer\` -> name it `security-baselines-x` or anything you like.

3. Back at the main window, use "Compare to Effective State" button to view what policies are included in the `security-baselines-x`.

4. As you will see, everything is according to what has been explicitly stated in the [GitHub's Readme page](https://github.com/HotCakeX/Harden-Windows-Security).



<br>



 
* [Virus Total scan resaults of Security-Baselines-X.zip](https://www.virustotal.com/gui/file/38b55080f0ab749ab32e2dce6b059768f9115662d9261163fb087d84c44a6678/details)
* `SHA256` Hash of Security-Baselines-X.zip:
```
38B55080F0AB749AB32E2DCE6B059768F9115662D9261163FB087D84C44A6678
```
* `SHA512` Hash of Security-Baselines-X.zip:
```
5E1E74B5D308AB6A683281A6281A892F3E0126FBB4ACD3983EEDAE68DFCD561BE0538C84EFDE5908C3E2F167E908BEC3FC990F2BA3EF7166719187377B886DAC
```

<details><summary>✨ View Virus Total Security Graph</summary>

<a href="https://www.virustotal.com/graph/embed/g6c49a695a5714f19bbb4934a430791dbeb71d28967114c389dee11fdc3b3baf0">![g6c49a695a5714f19bbb4934a430791dbeb71d28967114c389dee11fdc3b3baf0](https://user-images.githubusercontent.com/118815227/216070713-af8677ac-fe94-4485-9e2e-c1339a788ae4.png)</a>


</details>

<br>


#### To quickly and easily verify the file hashes, without even downloading the zip file, run this in PowerShell:
_if the output is `True`, then the file is safe as Virus Total website scanned._

```PowerShell
$wc = [System.Net.WebClient]::new()
$pkgurl = 'https://github.com/HotCakeX/Harden-Windows-Security/raw/main/GroupPolicy/Security-Baselines-X.zip'
$publishedHashSHA256 = '38B55080F0AB749AB32E2DCE6B059768F9115662D9261163FB087D84C44A6678'
$publishedHashSHA512 = '5E1E74B5D308AB6A683281A6281A892F3E0126FBB4ACD3983EEDAE68DFCD561BE0538C84EFDE5908C3E2F167E908BEC3FC990F2BA3EF7166719187377B886DAC'
$FileHashSHA256 = Get-FileHash -Algorithm SHA256 -InputStream ($wc.OpenRead($pkgurl))
$FileHashSHA512 = Get-FileHash -Algorithm SHA512 -InputStream ($wc.OpenRead($pkgurl))

$FileHashSHA256.Hash -eq $publishedHashSHA256 -and $FileHashSHA512.Hash -eq $publishedHashSHA512
```
_Don't know what those commands are? [check this Microsoft Learn article](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash?view=powershell-7.3)_


<br>
<br>

# Using CSPs, Configuration service providers and provisioning packages (work in progress)



This command gets the information about all installed provisioning packages on your system.

```PowerShell

Get-ProvisioningPackage -AllInstalledPackages

```


[Configuration service providers for IT pros](https://learn.microsoft.com/en-us/windows/configuration/provisioning-packages/how-it-pros-can-use-configuration-service-providers)

[Settings changed when you uninstall a provisioning package](https://learn.microsoft.com/en-us/windows/configuration/provisioning-packages/provisioning-uninstall-package)

[Why Intune and CSPs are the future of Windows management instead of Group Policy](https://learn.microsoft.com/en-us/mem/intune/configuration/group-policy-analytics)

[Link to Microsoft Employee's comment](https://www.reddit.com/r/Intune/comments/pc4btv/comment/hai3o3s/?utm_source=share&utm_medium=web2x&context=3)

Download Windows Configuration Designer from [Microsoft Store](https://apps.microsoft.com/store/detail/windows-configuration-designer/9NBLGGH4TX22) or from [Windows ADK](https://learn.microsoft.com/en-us/windows-hardware/get-started/adk-install) or from [Windows insiders ADK](https://www.microsoft.com/en-us/software-download/windowsinsiderpreviewADK), to easily[ create provisioning packages](https://learn.microsoft.com/en-us/windows/configuration/provisioning-packages/provisioning-create-package) for your device(s)

You can use [gpresult](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/gpresult) to see more info about Group Policies on your computer

```PowerShell

# What policies are applied to your computer:
gpresult /z
# or
gpresult /v

# What policies are applied to the current user:
gpresult /scope user /v

```

We can manually backup and restore Group Policy settings by copying this folder and all of its content:

`C:\Windows\System32\GroupPolicy`
