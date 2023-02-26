# Target Scenario: Fully managed devices

<br>

This page helps you create and deploy a WDAC policy for fully managed devices using Event Viewer audit logs. [***There are more ways to do this.***](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/create-wdac-policy-for-fully-managed-devices) Devices can either be centrally managed via MDM, Intune etc. or they can be home devices, devices that are private and don't belong to any organization, or the computer of someone that you want to keep 100% safe and secure [so that even the device's owner can't willingly or forcefully compromise themselves,](https://github.com/HotCakeX/Harden-Windows-Security/wiki/How-to-Create-and-Deploy-a-Signed-WDAC-Policy-(Windows-Defender-Application-Control)) the possibilities are endless.


Since this scenario includes using explicit Allow rules for files and certificates/singers, there is no need to use/include [Microsoft recommended driver block rules](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/microsoft-recommended-driver-block-rules) or [Microsoft recommended block rules](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/microsoft-recommended-block-rules), because anything not allowed by the policies we are going to make are automatically denied/blocked.

<br>

# Prepare a Virtual Machine

Install Hyper-V role from optional Windows features if you haven't already.

```PowerShell
 if((get-WindowsOptionalFeature -Online -FeatureName Containers-DisposableClientVM).state -eq 'disabled'){enable-WindowsOptionalFeature -Online -FeatureName Containers-DisposableClientVM -All -norestart}
 ```

<br>

 Download the latest Windows `.ISO` file [from Microsoft website](https://www.microsoft.com/software-download/), create a new VM with it, install Windows and log in. Fully update Windows and then restart to apply the updates. You can create a Hyper-V checkpoint at this point so that you can return back to this clean state later on if you need to.

<br>

# Prepare a Base policy

Copy the `AllowMicrosoft.xml` [example policy](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/example-wdac-base-policies) located in `%OSDrive%\Windows\schemas\CodeIntegrity\ExamplePolicies\AllowMicrosoft.xml`, to another location like desktop.

<br>

Open a PowerShell console and run this command to set `3 Enabled:Audit Mode` [rule option](https://learn.microsoft.com/en-us/powershell/module/configci/set-ruleoption) and activate Audit mode for `AllowMicrosoft.xml` Policy.

```PowerShell
Set-RuleOption -FilePath <Path to AllowMicrosoft.xml> -Option 3
```

<br>

Copy the new `AllowMicrosoft.xml` policy file to `C:\Windows\System32\CodeIntegrity\CiPolicies\Active` in the Virtual Machine (VM) and then restart the VM.

<br>

After deploying the `AllowMicrosoft` policy in Audit mode and restarting the VM, Install all of the programs that you want to create trust for in the VM. These are the programs that you want to allow to run and be installed on the target system once you've deployed the WDAC policy.

Installing 3rd party non-Microsoft programs, while `AllowMicrosoft` policy in Audit mode is deployed on the VM, creates event logs for each of the programs and their files. These event logs are exactly what we need to identify and create Allow rules for the detected files.

 Only files that are executed and run generate event logs, so by simply installing a program using its installer, we can't trigger event log generation for each of the components and executables that each program has. So, after installing the programs, run each of them, use them a bit as you normally would so that all of the programs' components are executed and event logs generated for them.

<br>

# Generate supplemental policy

Now, you need to run <a href="#the-script">this script (at the bottom of this page)</a> which will automates the following tasks for you:

* Creates a working directory called "WDAC" in the current User's folder and copies `AllowMicrosoft.xml` file from `C:\Windows\schemas\CodeIntegrity\ExamplePolicies\` to "WDAC" folder, then resets its policy ID.

* [Uses audit events to create WDAC policy file](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/audit-windows-defender-application-control-policies) with the Level `LeafCertificate` and Fallbacks `SignedVersion, FileName, FilePublisher, Hash`, for files that currently exist on the disk.
* Creates Hash rules for files that Event viewer logged but are no longer available on the disk, thus can't be detected by the previous step.
* Creates a policy XML file that has no rules, uses it as a template to store the Rules and Rule Refs created in the previous step.
* Converts the new policy file from Base policy mode to supplemental policy mode of the base policy, AllowMicrosoft.
* Merges the policy file generated from Audit event logs (Files that currently exist on the disk) with the one that contains hash rules (Files that are no longer on the disk), and creates the final policy file.
* Sets rule options for both AllowMicrosoft and Supplemental policies.
* Converts the final policy and base policy to `.cip` binary files, ready to be deployed.

<br>

# Files in the WDAC folder:

### Important files
* `AllowMicrosoft.xml`: The default official policy copied from Windows folder, in Enforcement mode.
* `SupplementalPolicy.xml`: The supplemental policy created using the script.
* `{GUID}.cip`: Binary file for `AllowMicrosoft` Policy, ready for deployment.
* `{GUID}.cip`: Binary file for `SupplementalPolicy` policy, ready for deployment.

<br>

### Informational files


* `Policy_LeafCertificate_FallBack_SignedVersion_FileName_FilePublisher_Hash.xml`: The policy file generated from Audit Event logs based on the specified Level and Fallback parameters.
* `FileRulesAndFileRefs.txt`: Contains the File Rules and Rule refs for the Hash of the files that no longer exist on the disk.
* `DeletedFilesHashes.XML`: policy file that contains File Rules and Rule refs for the files that no longer exist on the disk.
* `Warnings.txt`: Warnings about files that are no longer available on the disk, auto-generated when you run `New-CIPolicy` cmdlet in audit mode to capture Event logs.


<br>

So, after deploying the `AllowMicrosoft` and `SupplementalPolicy` on a system, only these programs will be allowed to run and anything else will be blocked:

1. Programs signed by the Microsoft product root certificate.
2. Programs you installed on the VM during the audit mode.

<br>

# Deploy the WDAC policy

**You must Sign the WDAC policy** if you want to deploy it on a system where user has Administrator privileges because an Administrator can easily disable and/or delete the WDAC policy that you deployed.

Even if you are deploying it on systems where users only have Standard privileges (non-admin), it's still highly recommended to cryptographically Sign the WDAC policy [to eliminate **any** possibility of tampering.](https://github.com/HotCakeX/Harden-Windows-Security/wiki/How-to-Create-and-Deploy-a-Signed-WDAC-Policy-(Windows-Defender-Application-Control)#system-behavior)

[**Refer to this Wiki page for all the information about how to Sign and Deploy a Signed WDAC policy.**](https://github.com/HotCakeX/Harden-Windows-Security/wiki/How-to-Create-and-Deploy-a-Signed-WDAC-Policy-(Windows-Defender-Application-Control))



Once you have your `.cip` policy binary files, you can deploy all of them (Base policy and supplemental policies) at once by copying them to `C:\Windows\System32\CodeIntegrity\CiPolicies\Active` or use [other deployment methods explained in the Microsoft documents.](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/windows-defender-application-control-deployment-guide)


<br>


# The Script


```PowerShell
# Make sure there is no lingering variable from previous runs - prevent the outfile from getting duplicate rules/ruleRefs if user run this script multiple times
Remove-Variable * -ErrorAction SilentlyContinue
# Create a working directory in user's folder
new-item -Type Directory -Path "$home\WDAC" -Force | Out-Null
Set-Location "$home\WDAC"
# Take the AllowMicrosoft.xml policy file from Windows folder and use it as the base policy - reset its policy ID and make sure it doesn't have Audit mode rule option
Copy-Item -Path C:\Windows\schemas\CodeIntegrity\ExamplePolicies\AllowMicrosoft.xml -Destination .\
Set-CIPolicyIdInfo -FilePath .\AllowMicrosoft.xml -ResetPolicyID | Out-Null
# define the location of the base policy
$BasePolicy = "$home\WDAC\AllowMicrosoft.xml"
# produce policy XML file from event viewer logs
Write-Host "Scanning Windows Event logs and creating a policy file, please wait..." -ForegroundColor Cyan
New-CIPolicy -FilePath .\Policy_LeafCertificate_FallBack_SignedVersion_FileName_FilePublisher_Hash.xml -Audit -Level LeafCertificate -Fallback SignedVersion, FileName, FilePublisher, Hash -UserPEs -MultiplePolicyFormat -UserWriteablePaths 3> Warnings.txt

# List every \Device\Harddiskvolume - Needed to resolve the file pathes to detect which files in even Event viewer logs are no longer present on the disk - https://superuser.com/questions/1058217/list-every-device-harddiskvolume
$ScriptBlock = {
    $signature = @'
[DllImport("kernel32.dll", SetLastError=true)]
[return: MarshalAs(UnmanagedType.Bool)]
public static extern bool GetVolumePathNamesForVolumeNameW([MarshalAs(UnmanagedType.LPWStr)] string lpszVolumeName,
       [MarshalAs(UnmanagedType.LPWStr)] [Out] StringBuilder lpszVolumeNamePaths, uint cchBuferLength, 
       ref UInt32 lpcchReturnLength);

[DllImport("kernel32.dll", SetLastError = true)]
public static extern IntPtr FindFirstVolume([Out] StringBuilder lpszVolumeName,
  uint cchBufferLength);

[DllImport("kernel32.dll", SetLastError = true)]
public static extern bool FindNextVolume(IntPtr hFindVolume, [Out] StringBuilder lpszVolumeName, uint cchBufferLength);

[DllImport("kernel32.dll", SetLastError = true)]
public static extern uint QueryDosDevice(string lpDeviceName, StringBuilder lpTargetPath, int ucchMax);

'@;
    Add-Type -MemberDefinition $signature -Name Win32Utils -Namespace PInvoke -Using PInvoke, System.Text;

    [UInt32] $lpcchReturnLength = 0;
    [UInt32] $Max = 65535
    $sbVolumeName = New-Object System.Text.StringBuilder($Max, $Max)
    $sbPathName = New-Object System.Text.StringBuilder($Max, $Max)
    $sbMountPoint = New-Object System.Text.StringBuilder($Max, $Max)
    [IntPtr] $volumeHandle = [PInvoke.Win32Utils]::FindFirstVolume($sbVolumeName, $Max)
    do {
        $volume = $sbVolumeName.toString()
        $unused = [PInvoke.Win32Utils]::GetVolumePathNamesForVolumeNameW($volume, $sbMountPoint, $Max, [Ref] $lpcchReturnLength);
        $ReturnLength = [PInvoke.Win32Utils]::QueryDosDevice($volume.Substring(4, $volume.Length - 1 - 4), $sbPathName, [UInt32] $Max);
        if ($ReturnLength) {
            $DriveMapping = @{
                DriveLetter = $sbMountPoint.toString()
                VolumeName  = $volume
                DevicePath  = $sbPathName.ToString()
            }

            Write-Output (New-Object PSObject -Property $DriveMapping)
        }
        else {
            Write-Output "No mountpoint found for: " + $volume
        } 
    } while ([PInvoke.Win32Utils]::FindNextVolume([IntPtr] $volumeHandle, $sbVolumeName, $Max));

}
# using script block here because otherwise this command and the command below wouldn't both output to the console
$results = Invoke-Command -ScriptBlock $ScriptBlock

#(resutt | Select-Object DriveLetter, DevicePath | Where-Object { $_.DriveLetter -ne ""}).driveletter
#($results | Select-Object DriveLetter, DevicePath | Where-Object { $_.DriveLetter -ne ""}).devicepath
#$results | Select-Object DriveLetter, DevicePath | Where-Object { $_.DriveLetter -ne ""}
  
# Get Event viewer logs for code integrity - check the file path of all of the files in the log, resolve them using the command above - show files that are no longer available on the disk
$block2 = {
    foreach ($event in Get-WinEvent -FilterHashtable @{LogName = 'Microsoft-Windows-CodeIntegrity/Operational'; ID = 3076 }) {
        $xml = [xml]$event.toxml()
        $xml.event.eventdata.data |
        ForEach-Object { $hash = @{} } { $hash[$_.name] = $_.'#text' } { [pscustomobject]$hash } |
        ForEach-Object {
            if ($_.'File Name' -match ($pattern = '\\Device\\HarddiskVolume(\d+)\\(.*)$')) {
                $hardDiskVolumeNumber = $Matches[1]
                $remainingPath = $Matches[2]
                $getletter = $results | Where-Object { $_.devicepath -eq "\Device\HarddiskVolume$hardDiskVolumeNumber" }
                $usablePath = "$($getletter.DriveLetter)$remainingPath"
                $_.'File Name' = $_.'File Name' -replace $pattern, $usablePath
            }
            if (-NOT (Test-Path $_.'File Name')) {
                $_ | Select-Object FileVersion, 'File Name', PolicyGUID, 'SHA256 Hash', 'SHA256 Flat Hash', 'SHA1 Hash', 'SHA1 Flat Hash'
            }
        }
    }
}
# using script block here because otherwise this command and the command above wouldn't both output to the console
$block2results = Invoke-Command -ScriptBlock $block2

# Create File Rules based on hash of the files no longer available on the disk and store them in the $Rules variable
$i = 1
$imax = ($block2results).count
while ($i -le $imax) {
    $block2results | ForEach-Object {  
        $Rules += Write-Output "`n<Allow ID=`"ID_ALLOW_AA_$i`" FriendlyName=`"$($_.'File Name') SHA256 Hash`" Hash=`"$($_.'SHA256 Hash')`" />"
        $Rules += Write-Output "`n<Allow ID=`"ID_ALLOW_AB_$i`" FriendlyName=`"$($_.'File Name') SHA256 Flat Hash`" Hash=`"$($_.'SHA256 Flat Hash')`" />"
        $Rules += Write-Output "`n<Allow ID=`"ID_ALLOW_AC_$i`" FriendlyName=`"$($_.'File Name') SHA1 Hash`" Hash=`"$($_.'SHA1 Hash')`" />"
        $Rules += Write-Output "`n<Allow ID=`"ID_ALLOW_AD_$i`" FriendlyName=`"$($_.'File Name') SHA1 Flat Hash`" Hash=`"$($_.'SHA1 Flat Hash')`" />"
        $i++
    }
}
# Create File Rule Refs based on the ID of the File Rules above and store them in the $RulesRefs variable
$i = 1
$imax = ($block2results).count
while ($i -le $imax) {
    $block2results | ForEach-Object { 
        $RulesRefs += Write-Output "`n<FileRuleRef RuleID=`"ID_ALLOW_AA_$i`" />"
        $RulesRefs += Write-Output "`n<FileRuleRef RuleID=`"ID_ALLOW_AB_$i`" />"
        $RulesRefs += Write-Output "`n<FileRuleRef RuleID=`"ID_ALLOW_AC_$i`" />"
        $RulesRefs += Write-Output "`n<FileRuleRef RuleID=`"ID_ALLOW_AD_$i`" />"
        $i++
    }
}  
# Save the the File Rules and File Rule Refs to the Out-File FileRulesAndFileRefs.txt in the current working directory
$Rules + $RulesRefs | Out-File FileRulesAndFileRefs.txt

# Create an empty Policy XML template file
Write-Host "Creating a template policy file, please wait..." -ForegroundColor Cyan
New-CIPolicy -FilePath .\policy.xml -Audit -Level None -MultiplePolicyFormat 3> $null
# Store our $Rules in the FileRules section of this empty policy template
$xmlAsText = (Get-Content '.\policy.xml' -Raw)
$pattern1 = "<FileRules />"
$realcontent = "<FileRules>$Rules</FileRules>"
# create a new file called DeletedFilesHashes.XML that now contains template policy PLUS our File Rules from $Rules variable
$xmlAsText -Replace ($pattern1, $realcontent) | Set-Content ".\DeletedFilesHashes.XML"

# Read the new DeletedFilesHashes.XML policy file
$xmlAsText = (Get-Content ".\DeletedFilesHashes.XML" -Raw)

# Delete the empty policy file we generated to use as template
remove-item .\policy.xml

# Store our $RulesRefs in the FileRulesRefs section of the Signing Scenarios
# Using regex here because haven't had luck figuring out how to create a compatible Signing Scenario Value number and ID
$pattern2 = '<SigningScenario[\s]Value="12"[\s]ID="ID_SIGNINGSCENARIO_WINDOWS"[\s][\s\S].*[\s\S].*[\s\S].*'
$xmlAsText -match $pattern2
$currentRules = $matches[0]
$RulesReftoReplace = @"
<SigningScenario Value="12" ID="ID_SIGNINGSCENARIO_WINDOWS" FriendlyName="Auto generated policy on 02-21-2023">
<ProductSigners>
<FileRulesRef>
$RulesRefs
</FileRulesRef>
</ProductSigners>
</SigningScenario>
"@
$NewRules = $RulesReftoReplace + $currentRules
$xmlAsText -Replace ($pattern2, $NewRules) | Set-Content ".\DeletedFilesHashes.XML"

# Merge the policy file we created at first using Event Viewer logs, with the policy file we created for Hash of the files no longer available on the disk
Merge-CIPolicy -PolicyPaths .\Policy_LeafCertificate_FallBack_SignedVersion_FileName_FilePublisher_Hash.xml, .\DeletedFilesHashes.XML -OutputFilePath .\SupplementalPolicy.xml

$xml = [xml](Get-Content ".\SupplementalPolicy.xml")
$PolicyID = $xml.SiPolicy.PolicyID
write-host  "This is the GUID of the Supplemental Policy: $PolicyID" -ForegroundColor Magenta
# Convert the SupplementalPolicy.XML policy file from base policy to supplemental policy of our base policy
Set-CIPolicyIdInfo -FilePath ".\SupplementalPolicy.xml" -BasePolicyToSupplementPath $BasePolicy

# Set the base policy rule options 
@(0, 2, 6, 11, 12, 16, 17, 18, 19, 20) | ForEach-Object { Set-RuleOption -FilePath $BasePolicy -Option $_ }
@(1, 3, 4, 5, 7, 8, 9, 10, 13, 14, 15) | ForEach-Object { Set-RuleOption -FilePath $BasePolicy -Option $_ -Delete }

# Set the Supplemental policy rule options
@(0, 1, 2, 3, 4, 8, 9, 10, 11, 12, 15, 16, 17, 19, 20) | ForEach-Object { Set-RuleOption -FilePath ".\SupplementalPolicy.xml" -Option $_ -Delete }

# Set the hypervisor Code Integrity option for Base and Supplemental policies to Strict
Set-HVCIOptions -Strict -FilePath $BasePolicy 
Set-HVCIOptions -Strict -FilePath ".\SupplementalPolicy.xml"

# convert the Supplemental Policy file into .cip binary file
ConvertFrom-CIPolicy ".\SupplementalPolicy.xml" "$policyID.cip"
# convert the Base policy file into .cip binary file
$xml = [xml](Get-Content ".\AllowMicrosoft.xml")
$PolicyID = $xml.SiPolicy.PolicyID
write-host  "This is the GUID of the Base Policy: $PolicyID" -ForegroundColor Magenta
ConvertFrom-CIPolicy .\AllowMicrosoft.xml "$policyID.cip"
```

