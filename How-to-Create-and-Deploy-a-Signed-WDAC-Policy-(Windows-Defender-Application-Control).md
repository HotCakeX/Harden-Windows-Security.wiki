# Introduction

* By deploying a **Signed** Windows Defender Application Control policy, a system will be secure and resistant to any form of tampering ([if coupled with Bitlocker and other built-in security features](https://github.com/HotCakeX/Harden-Windows-Security)), in a way that **even the system administrator can't tamper or disable this security policy.**

* The [**only** way for this security feature](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/disable-windows-defender-application-control-policies#removing-wdac-policies) to be turned off, modified, updated or disabled will be to have access to the certificate and certificate's private keys used to sign it.

* [Refer to Microsoft's website](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/windows-defender-application-control-design-guide) or [my other wiki posts](https://github.com/HotCakeX/Harden-Windows-Security/wiki/Introduction) If you want to learn about WDAC itself and how to create a customized WDAC for your own environment.

* Always test and deploy your WDAC policy in Audit mode first to make sure it works correctly, before deploying the Signed version of it.

<br>

# TL;DR (Short version)

1. Install the latest Windows Server, Install AD/DS and AD/CS roles on it. (≈20 mins depending on hardware and if downloaded ISO or VHDX)
2. Use the Enterprise CA's code signing template to create a customized certificate template for WDAC Signing (≈5 minutes)
3. Generate the certificate and use it to sign the WDAC Policy (≈3 minutes)

That's essentially everything we have to do. So, if you are already familiar with the concepts, you can go straight to the bottom of this page and use the resources section to refer to Microsoft guides to create and deploy the Signed WDAC policy.

But if you aren't familiar, keep reading as I've thoroughly explained every step to set up Windows Server, generate signing certificate and sign the WDAC policy. It takes less than 30 minutes for me and depending on the hardware, it can even take less time, but if you will be following the guide and applying it in real time, it can take roughly 1 hour.

<br>

***

<br>

# Prerequisites

* Latest Windows Server, it's free for 180 days for evaluation and comes in ISO and VHDX formats. Preferably use Windows Server insider vNext because it has the newest features and visual upgrades.
  - [Download Windows Server 2022](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2022) from [Microsoft Evaluation Center](https://www.microsoft.com/en-us/evalcenter)
  - [Download Windows Server insider vNext](https://www.microsoft.com/en-us/software-download/windowsinsiderpreviewserver)

<br>

Once we have our Windows installation media (ISO or VHDX), we need to set up a Hyper-V VM on our host. For this guide, our host is a Windows 11 pro for workstations machine.

Create a Hyper-V VM with these specifications:

* Secure Boot
* Trusted Platform Module (TPM)
* At least 4 virtual processors
* At least 4 GB RAM
* At least ~20 GB storage
* Create 1 Hyper-V Private Virtual switch in Virtual Switch Manager of Hyper-V manager, then add it as network adapter hardware to the VM.

<br>

# Windows Server VM setup

After Windows Server installation has finished, you can create a [Hyper-V standard checkpoint](https://learn.microsoft.com/en-us/virtualization/hyper-v-on-windows/user-guide/checkpoints) so you'll be able to restore the VM's state to this point in time if you misconfigure something later on.

<br>

### Rename the server

Choose a meaningful name, like `CAServer`. Use this [PowerShell cmdlet](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/rename-computer) to easily do that, it will restart the server to apply the new name.

```PowerShell
Rename-Computer CAServer -Restart
```

<br>

### Using GUI: Install Active Directory Domain Services

From Server Manager => Add Roles and Features => Role-based or feature-based installation => Select the current server you are on => Select Active Directory Domain Services from the list => Select "Add Features" => Continue the rest of the steps by selecting Next.

After installation is over, open the notifications in the Server Manager, (there will probably be a yellow icon on it), Select "Promote this server to a domain controller".

In the Deployment Configuration window that will be opened, select "Add a new forest" and in the Root domain name, enter a domain name.

It can be anything, even `Bing.com`, but for our usage let's use `CAServer.com`. On the next step, set a password for DSRM (Directory Services Restore Mode), It needs to have uppercase, lowercase and numbers (e.g. Bing6969), write this password down somewhere, like in Sticky notes app on your host.

Next, choose a NetBIOS domain name, the default one will be OK. Confirm and proceed with the rest of the steps by selecting Next and at the end select Install. Wait for the installation to finish. It will restart the Server once the Installation is finished.

<br>

### Using PowerShell: Install Active Directory Domain Services

Install (AD DS) role

```PowerShell
Install-windowsfeature -name AD-Domain-Services -IncludeManagementTools
```

Install a forest and set a forest password

```PowerShell
$password = ConvertTo-SecureString 'Bing6969' -AsPlainText -Force

Install-ADDSForest -DomainName CAServer.com -DomainNetbiosName CASERVER0 -SafeModeAdministratorPassword $password -InstallDNS:$false -Force
```

<br>
<br>

### Using GUI: Install Active Directory Certification Service and set up an Enterprise root CA (Certificate Authority)

From Server Manager => Add Roles and Features => Role-based or feature-based installation => Select the current server we are on => Select Active Directory Certification Service => Select Next for the rest of the steps and finally select install.

After installation is over, open the notifications in the Server Manager, (there will probably be a yellow icon on it), Select "Configure Active Directory Certificate Service on the destination server".

On the newly opened configuration window, on credentials section select next, on the Role services section check the box for `Certification Authority` and select next.

Select `Enterprise CA` (because Standalone CA does not support certificate templates that we are going to use) and select Next. On the CA Type section select `Root CA`. On the Private Key section select `Create a new private key`.

On the Cryptography section, for Cryptographic Provider choose `RSA#Microsoft Software Key Storage Provider`, for Key length choose `4096`, for Hash Algorithm choose `SHA512` and select Next. On the CA name section select next. On the Validity Period section set validity period to something like 50 Years. Select next for the rest of the sections and finally select Configure.

<br>

### Using PowerShell: Install Active Directory Certification Services and set up an Enterprise root CA

Install Active Directory Certificate Services

```PowerShell
Install-WindowsFeature Adcs-Cert-Authority -IncludeAllSubFeature
```

Install a new Enterprise CA

```PowerShell
Install-AdcsCertificationAuthority -CAType EnterpriseRootCa -CryptoProviderName "RSA#Microsoft Software Key Storage Provider" -KeyLength 4096 -HashAlgorithmName SHA512 -ValidityPeriod Years -ValidityPeriodUnits 50 -Force

```

Restart the server because it is required and Server Manager says it too

```PowerShell
Restart-Computer
```

Lastly do this so that Certification Authority option will be added to Server Manager => Tools and its GUI will become accessible and visible

```PowerShell
Add-WindowsFeature Adcs-Cert-Authority -IncludeManagementTools
```

<br>

### Configure the Validity period of the issued certificates on the server

[Microsoft official guide for this](https://learn.microsoft.com/en-us/troubleshoot/windows-server/identity/change-certificates-expiration-date)

We Increase the validity period of the certificates issued by the CA to 30 years:

```PowerShell
certutil -setreg ca\ValidityPeriod "Years" 
certutil -setreg ca\ValidityPeriodUnits "30"
```

*Restart the Server after this step.*

You can verify and confirm the results using these commands:

```PowerShell
certutil -getreg ca\ValidityPeriod 
certutil -getreg ca\ValidityPeriodUnits
```

<br>

### Follow the official guide to create certificate template and generate the signing certificate

Now open Certification Authority, you can do so by searching for it in Windows search or from Server Manager => Tools.
Once you open it, you can follow [the official guide from Microsoft](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/create-code-signing-cert-for-windows-defender-application-control) to create the certificate template for WDAC policy signing and then request and create a certificate.

<br>

Note that If the Server doesn't have at least 1 network adapter connected to it, then Certificate Templates don't load,
<details><summary>Screenshot</summary>

![image](https://user-images.githubusercontent.com/118815227/219699959-fdf7b0df-ddae-45f8-ab2e-4381e88cefb0.png)

</details>

That's why our Hyper-V VM Server has at least one Private Virtual Network Adapter.

<br>

The [guide suggests](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/create-code-signing-cert-for-windows-defender-application-control) using a client computer to request and create the certificate but since we are going to use the certificate for non-domain-joined computers and don't need to use the Active Directory, we can perform all the steps on the same Windows Server machine.

These are some optional ***deviations*** from the [official guide](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/create-code-signing-cert-for-windows-defender-application-control) that result in creating a successful and potentially more secure certificate for our WDAC policy signing:

* On the Compatibility tab, you can select Windows Server 2016 from the Certification Authority list and select Windows 10 / Windows Server 2016 from the Certificate recipient list.

* On the General tab, you can set the Validity period to 30 years and Renewal period to 22 years. (The maximum allowed Renewal period for the validity period we chose.)

* On the Cryptography tab, you can set the Provider Category to `Key Storage Provider` [(KSP)](https://learn.microsoft.com/en-us/windows/win32/secgloss/c-gly?redirectedfrom=MSDN#_security_cryptographic_service_provider_gly). Set the Algorithm Name to `RSA`. Set the Minimum key size to `4096`. Set Request hash to `SHA512`.

As the [Microsoft's guide](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/create-code-signing-cert-for-windows-defender-application-control) suggests, you need to go to security tab to verify account access of the user(s) requesting the certificate, **but since we are requesting and creating our certificate on the same CA server, we don't need to change anything there.**

<br>
<br>

# If we want to use a 2nd PC to do this, as suggested in Microsoft document

### Additional steps to perform on Windows Server

**If** you are going to create a new user account in "Active Directory Users and Computers" for use on the client VM, in Certification Authority when duplicating the certificate template, go to Security Tab and set the correct permissions for that user account so that it will be able to request and enroll the certificate.

For instance, since you are the only person who is going to use the Active Directory, you can even give `Full Control` permission to `Authenticated Users` group.

Alternatively, you can use the same administrator account that you are currently using on Windows Server, which exists by default in the Active Directory, to log into the other client computer. One can log into multiple computers with the same user account across an Active Directory domain. There is no limit by default to how many concurrent logins an active directory user can have.

Make sure the Windows Server and Windows client VMs both use the same Hyper-V Private Virtual switch network adapter. The VMs need to have static IP addresses on the same subnet in order to communicate with each other.

Go to Windows Settings => Network & Internet => Ethernet => in "IP Assignment" select "Edit" => Set it to "Manual" => Toggle the IPv4 => in IP Address Enter `10.10.10.1` and in Subnet Mask enter `255.0.0.0`. Without configuring anything else, save it.

Use the Edit button for DNS server assignment, set it to Manual, toggle the IPv4 button and in the Preferred DNS field enter `127.0.0.1`. Save everything and exit settings.

<br>

### Steps to perform on Client VM

Make sure the client VM is running the latest version of Windows, and it follows the same prerequisites explained above.

Go to Windows Settings => Network & Internet => Ethernet => in "IP Assignment" select "Edit" => Set it to "Manual" => Toggle the IPv4 => in IP Address Enter `10.10.10.2` and in Subnet Mask enter `255.0.0.0`. Without configuring anything else, save it.

Now use the Edit button for DNS server assignment, set it to Manual, toggle the IPv4 button and in the Preferred DNS field enter the static IP address of the Windows Server VM, which was `10.10.10.1`. Save everything and exit settings.

Open an elevated PowerShell and [enter this](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/add-computer) to join the Active Directory domain:

```PowerShell
Add-Computer -DomainName <Domain> -Restart
```

You will be asked for credentials. If you are going to use the same Administrator account from Windows Server, use `Administrator` for username and enter the password of the Windows Server in the password field, otherwise use the password you set when creating the new user account in Active Directory Users and Computers.

After the client machine restarted, use `Other user` option on the lock screen and this time you will be using the Active Directory credentials to log into the machine. If using the built-in Administrator account, the password will be the same as the password on Windows Server account, but the username will be in the <Username@Domain> format, so in this case, it will be `Administrator@CAServer.com`.

Since you are using Administrator account, you can by default use Enhanced session in Hyper-V too.

To request the certificate and enroll it, you can follow [the official Microsoft guide](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/create-code-signing-cert-for-windows-defender-application-control).

<br>

<br>

# Create a Signed WDAC policy

Once we have the certificate in the User Certificates store of either the Windows Server or client machine, (depending on whichever method you used), Right-click on it => All tasks => Export. Export the **Private key** and export all the Extended Properties, set a password for the certificate and set Encryption to `AES256-SHA256`. Select a location to export and it will create a `.pfx` file.

You also need to export the certificate **without private key**, in `DER encoded binary X.509` format which will create a `.cer` certificate file. We need this certificate to sign the WDAC policy.

It is important to keep these 2 files, specially `.pfx` that contains the private key, in a safe place, such as [OneDrive Personal Vault](https://support.microsoft.com/en-us/office/protect-your-onedrive-files-in-personal-vault-6540ef37-e9bf-4121-a773-56f98dce78c4), so that if you delete all the VMs you created, you will be able to continue using the same certificate to sign further WDAC policies and supplemental policies, at least for the next 22 years, before it needs a renewal. As you can see, all of that setup must be done just once ***every few decades.***

The [Personal Information Exchange (.pfx)](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/personal-information-exchange---pfx--files) file has great importance because it contains the Public key and **Private key** of the certificate so anyone who has access to this file [can disable](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/disable-windows-defender-application-control-policies#removing-wdac-policies) the deployed Signed WDAC policy. It should never be shared with anyone outside your circle of trust. It is a password-protected file by nature.

<br>

## [Uee `New-ConfigWDAC` module](https://github.com/HotCakeX/Harden-Windows-Security/wiki/New-ConfigWDAC#-sign_deploy_policy) to easily sign and deploy a WDAC policy

### `New-ConfigWDAC` [module](https://github.com/HotCakeX/Harden-Windows-Security/wiki/New-ConfigWDAC) with the `-Sign_Deploy_Policy` [parameter](https://github.com/HotCakeX/Harden-Windows-Security/wiki/New-ConfigWDAC#-sign_deploy_policy) can automate the entire process of signing and deploying a signed WDAC policy. **alternatively, keep on reading for the manual workflow.**

<br>

Assuming you put the `.cer` certificate file called `WDACSigning.cer` and the `.xml` WDAC policy file called `policy.xml` in the same directory, run this in PowerShell ([Following Microsoft's guide](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/use-signed-policies-to-protect-windows-defender-application-control-against-tampering#verify-and-deploy-the-signed-policy)):

<br>

[To add the details of the certificate to the WDAC Policy](https://learn.microsoft.com/en-us/powershell/module/configci/add-signerrule)

```PowerShell
Add-SignerRule -FilePath .\policy.xml -CertificatePath .\WDACSigning.cer -Update -User -Kernel
```

<br>

* Make sure you **add** the `-Supplemental` parameter to the command above when signing a base WDAC policy that is going to have supplemental policies later on. That parameter can only be used for a base policy.

* **Using `-Supplemental` parameter with `Add-SignerRule` cmdlet on a Supplemental policy will cause boot failure after deploying it, because that parameter should only be used when adding singer rules to a base policy.**

<br>

[Set the hypervisor Code Integrity option for the WDAC policy file to `Strict`](https://learn.microsoft.com/en-us/powershell/module/configci/set-hvcioptions). We need to do this even if we did it previously, because after running `Add-SignerRule` cmdlet, the `<HvciOptions>` resets to `0`.

```PowerShell
Set-HVCIOptions -Strict -FilePath <Path to FinalPolicy.xml policy file>
```

<br>

To remove the `<Option>Enabled:Unsigned System Integrity Policy</Option>` from the WDAC policy

```PowerShell
Set-RuleOption -FilePath .\policy.xml -Option 6 -Delete
```

<br>

To convert the WDAC policy file to a binary `.cip` file so that it can be consumed by the WDAC engine in Windows.

**You must replace** the GUID in the command below with the one inside your own `.xml` WDAC policy file. Open it in Edge browser and copy the GUID value between the `<PolicyID> ... </PolicyID>`.

```PowerShell
ConvertFrom-CIPolicy .\policy.xml "{89BD18CC-6CC3-4EFF-BE87-DD11134705D3}.cip"
```

<br>

Use the `signtool.exe` to sign the `.cip` policy binary file

* [Download the latest Windows SDK **installer**](https://developer.microsoft.com/en-us/windows/downloads/windows-sdk/) (we don't need ISO because it includes all the tools), run it and only select `Windows SDK Signing Tools for Desktop Apps` to install. After that go to `C:\Program Files (x86)\Windows Kits\10\bin`, navigate the folders based on version and hardware architecture and you will find `signtool.exe` in there. You can even copy the executable to the location where WDAC policy and certificate is since it's portable, or save it to another folder for later usage on another system where SDK is not installed.

* *SignTool is also included in the [Windows ADK](https://learn.microsoft.com/en-us/windows-hardware/get-started/adk-install) but the one in SDK is the newest and recommended place to get it.*

* *Use [the Call operator](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_operators#call-operator-) `&` in the commands below.*

<br>

```PowerShell
& <Path to signtool.exe> sign -v -n "Certificate's common name" -p7 . -p7co 1.3.6.1.4.1.311.79.1 -fd sha256 <Path to .cip binary file>
```

<br>

If you used the deviation methods and created the certificate using the stronger `SHA512` hashing algorithm, you can [use this command](https://learn.microsoft.com/en-us/dotnet/framework/tools/signtool-exe) instead. `-fd` Specifies the file digest algorithm to use for creating file signatures. Specifying the string `certHash` will default to the algorithm used on the signing certificate.

```PowerShell
& <Path to signtool.exe> sign -v -n "Certificate's common name" -p7 . -p7co 1.3.6.1.4.1.311.79.1 -fd certHash <Path to .cip binary file>
```

When complete, the commands should output a signed policy file with a `.p7` extension. You must rename the file to `{GUID}.cip` where `{GUID}` is the `<PolicyId>` from your original WDAC policy XML.

<br>

# Deploy Signed WDAC Policy

* [Use the official guide for information and deployment](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/deployment/deploy-wdac-policies-with-script#deploying-signed-policies)

* [You can use the Extras section below to interact with the EFI partition in an unofficial way](https://github.com/HotCakeX/Harden-Windows-Security/wiki/How-to-Create-and-Deploy-a-Signed-WDAC-Policy-(Windows-Defender-Application-Control)#extras-how-to-interact-with-the-hidden-efi-partition)

<br>

# System Behavior

### Activation Process

After we copy the signed WDAC policy file `.cip` to the `EFI` and Windows folder, and restart one time, we can see in System Information that WDAC user-mode is being enforced and when you try to install an application not permitted by the deployed policy, it will be successfully blocked. At this point, since we are using UEFI Secure Boot, the **Anti Tampering** protection of the **Signed WDAC** kicks in and starts protecting WDAC policy against any tampering. We need to reboot the system one more time at least, [to verify everything](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/use-signed-policies-to-protect-windows-defender-application-control-against-tampering#verify-and-deploy-the-signed-policy) and make sure there is no boot failure.

<br>

### If Someone forcefully deletes the deployed WDAC policy file

* Deleting the `.cip` policy file from `C:\Windows\System32\CodeIntegrity\CiPolicies\Active` and then restarting the system multiple times won't have any effect at all on the status of WDAC. It will continue to work, and enforcement status will be shown in System Information. **This is how it protects itself against rogue administrators.**

* Deleting the `.cip` policy file from the `EFI` partition located at `\EFI\Microsoft\Boot\CIPolicies\Active` and restarting the device will result in a boot failure. Before system restart, nothing happens and it will remain active. This is another self-protection method of a Signed WDAC policy. To recover from this state, the person will need to disable Secure Boot in the UEFI firmware settings. There are only 3 scenarios at this point:

1. If, as suggested in the [Security Recommendations](https://github.com/HotCakeX/Harden-Windows-Security#security-recommendations), you set a strong password for the UEFI firmware of your hardware, they can't access the firmware. This security measure [alongside the rest of the Windows built-in security features](https://github.com/HotCakeX/Harden-Windows-Security) such as Bitlocker device encryption will provide the **Ultimate protection for a Windows device against any threats and any person, no matter physical, real-life or Internet threats.**

2. If UEFI firmware is not password protected, the person can disable Secure Boot and/or TPM in UEFI firmware settings, they can even flash the entire UEFI firmware memory by physically abusing the device to get past the UEFI password, but since the device is Bitlocker protected, **a total Lock Down will be triggered** and the person will need to provide the 48-digit recovery key of the OS drive in order to even complete the boot process into Windows lock screen. Assuming the person also has access to the Windows PIN, they will also need to provide 48-digit recovery password of any subsequent Bitlocker protected drive(s) in order to access them (if the drive(s) aren't set to be auto-unlocked with OS drive). **This is more than Security-In-Depth.**

3. Since steps 1 and 2 are impossible to bypass for a rouge person, there will be only one option left. To completely recycle the physical device, get rid of the inaccessible hardware such as SSD and then sell the remaining hardware parts. Either way, **your data remains secure and inaccessible to any unauthorized person(s) at all times.**

<details><summary>Screenshot of a message after forcefully deleting a Signed WDAC policy from the EFI partition</summary>

![image](https://user-images.githubusercontent.com/118815227/219513251-3722745f-1aa5-4b5c-b4b0-e1a928b786a1.png)

</details>

<br>

### When we activate Smart App Control

After completely deploying the Signed WDAC policy, if we turn on Smart App Control, which is [a variation of WDAC](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/example-wdac-base-policies), then it will take control of the Windows Defender Application Control User Mode Policy. After turning off Smart App Control, the signed WDAC policy will automatically take the control. So, after deploying the Signed WDAC policy, Smart App Control can either be turned on or turned off, either way, the signed WDAC policy will not be disabled and will turn on as soon as Smart App Control is turned off.

<br>
<br>

# Extras: How to interact with the hidden EFI partition

Using [Diskpart](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/diskpart), Open an elevated PowerShell console and run these commands **one by one**:

```PowerShell
diskpart
list disk
# double check to make sure it's the correct disk if you have more than 1
select disk 0
list part
# The EFI partitions type is System, and its size is approximately 100MB, make sure you choose the correct one
select part 1
assign letter=z
```

<br>

The `EFI` partition will be available in This PC with letter `Z`, but you can't access it without modifying permissions. There is however an easier way to access it and manually copy the Signed WDAC policy binary in it. Open Task Manager as admin, select `Run New Task`, select `Browse` and now you can access drive `Z` (`EFI` partition) and copy the Signed `.cip` file in `Z:\EFI\Microsoft\Boot\CIPolicies\Active`.

<br>

# Extras: How to find the FQDN (Fully Qualified Domain Name) of the Windows Server

Using PowerShell

```PowerShell
(Get-ADComputer $(hostname)).DNSHostName
```

or

```PowerShell
"$env:computername.$env:userdnsdomain"
```

You can also use GUI of Server Manager => Local Server

The syntax is: `Computer_Name.Domain`

So, if:

* Computer Name: `CAServer`
* Domain: `CAServer.com`

then FQDN is: `CAServer.CAServer.com`

<br>

# Resources

* [Use signed policies to protect Windows Defender Application Control against tampering](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/use-signed-policies-to-protect-windows-defender-application-control-against-tampering)
* [Create a code signing cert for Windows Defender Application Control](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/create-code-signing-cert-for-windows-defender-application-control)
* [Deploying signed policies](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/deployment/deploy-wdac-policies-with-script#deploying-signed-policies)
* [WDAC Policy Wizard](https://webapp-wdac-wizard.azurewebsites.net/)
* [Generate Windows Defender Application Control (WDAC) policies Online](https://schneegans.de/windows/wdac-policy-generator/)
* [WDAC policy creation - Australian Government](https://desktop.gov.au/blueprint/abac/wdac-policy-creation.html)
* [Understand Windows Defender Application Control (WDAC) policy rules and file rules](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/select-types-of-rules-to-create)
* [Install Active Directory Domain Services](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-)
* [Install-AdcsCertificationAuthority](https://learn.microsoft.com/en-us/powershell/module/adcsdeployment/install-adcscertificationauthority)
* [Install the Certification Authority](https://learn.microsoft.com/en-us/windows-server/networking/core-network-guide/cncg/server-certs/install-the-certification-authority)
* [Comparison of Standard, Datacenter, and Datacenter: Azure Edition editions of Windows Server 2022](https://learn.microsoft.com/en-us/windows-server/get-started/editions-comparison-windows-server-2022?tabs=full-comparison)
* [Remove Windows Defender Application Control (WDAC) policies](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/disable-windows-defender-application-control-policies)
* [Add-SignerRule](https://learn.microsoft.com/en-us/powershell/module/configci/add-signerrule)
