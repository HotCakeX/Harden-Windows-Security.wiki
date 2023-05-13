# Available Parameters of Confirm-WDACConfig

<br>

## Confirm-WDACConfig -ListActivePolicies

![image](https://github.com/HotCakeX/Harden-Windows-Security/raw/main/images/Wiki%20APNGs/Confirm-WDACConfig%20-ListActivePolicies.apng)

```powershell
Confirm-WDACConfig [-ListActivePolicies] [-OnlyBasePolicies] [-OnlySupplementalPolicies]
```

<br>

Lists the non-System Base and Supplemental WDAC Policies using [CITool](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/operations/citool-commands) and displays their counts.

### Has 2 optional parameter

* `-OnlyBasePolicies`: Using this will only display Base policies.
* `-OnlySupplementalPolicies`: Using this will only display Supplemental policies.

<br>

***

<br>

## Confirm-WDACConfig -VerifyWDACStatus

![image](https://github.com/HotCakeX/Harden-Windows-Security/raw/main/images/Wiki%20APNGs/Confirm-WDACConfig%20-VerifyWDACStatus.apng)

```powershell
Confirm-WDACConfig [-VerifyWDACStatus]
```

<br>

Shows the [status](https://github.com/HotCakeX/Harden-Windows-Security/wiki/WDAC-Notes#how-to-verify-the-status-of-user-mode-and-kernel-mode-wdac-on-a-system) of User-mode and Kernel-mode application control.

<br>

***

<br>

## Confirm-WDACConfig -CheckSmartAppControlStatus

![image](https://github.com/HotCakeX/Harden-Windows-Security/raw/main/images/Wiki%20APNGs/Confirm-WDACConfig%20-CheckSmartAppControlStatus.apng)

```powershell
Confirm-WDACConfig [-CheckSmartAppControlStatus]
```

<br>

Checks the status of Smart App Control and reports the results on the console, including the evaluation mode expiration date.

<br>
