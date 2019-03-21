Download Invoke-LiveResponse and extract into Powershell profile.

#### Import:
`Import-Module Invoke-LiveResponse`
<br>
#### Help:
`Get-Help Invoke-LiveResponse -detailed`

#### One liner install:
On a Powershell 4+ collector machine, assuming you trust me, run the following proxy aware Powershell commands to download then install. The install places Invoke-LiveResponse into the running users profile.<br>
`$url="https://raw.githubusercontent.com/mgreen27/Invoke-LiveResponse/master/Content/Ancillaries/Get-Forensicating.ps1";[Net.ServicePointManager]::SecurityProtocol = "tls12, tls11, tls";$WebClient=(New-Object System.Net.WebClient);$WebClient.Proxy=[System.Net.WebRequest]::GetSystemWebProxy();$WebClient.Proxy.Credentials=[System.Net.CredentialCache]::DefaultNetworkCredentials;Invoke-Expression $WebClient.DownloadString($url)`<br>


<br><br>
#### Remote use via WinRM
For remote use over WinRM, I recommend setting WinRM up via Group policy for simplified deployment across all Powershell versions. Setting up WinRM is outside the scope of this wiki however, please see the [resource section](Resources) for some good resources and a detailed lab walkthrough.

For a quick and dirty emergency install, [Invoke-StartWinRM](https://github.com/mgreen27/Invoke-LiveResponse/blob/master/Content/Ancillaries/Invoke-LiveResponse-Ancilaries.ps1#L1) will turn on PSRemoting and configure appropriate credential configurations on Powershell 3 machines and above. Similarly, [Invoke-StopWinRM](https://github.com/mgreen27/Invoke-LiveResponse/blob/master/Content/Ancillaries/Invoke-LiveResponse-Ancilaries.ps1#L50) may also be used to revert changes. Keep in mind, this will initiate some forensic footprint.
![Invoke-StartWinRM](https://mgreen27.github.io/assets/article_images/2018-01-14-Invoke-LiveResponse/03invoke-startwinrm.png)


#### Credential Risk
To minimise credential risk, CredSSP (and any basic) authentication over WinRM should always be disabled. This results in a network logon type 3 and protected credentials of the account running WinRM. This has been implmented in Invoke-LiveResponse however the drawbacks here means our SMB share for copy use cases requires unauthenticated write access or credentials passed into the script at runtime. As share credentials will be pushed to the endpoint, best practice would be to create temporary account/access to our share for the duration of our redirected file acquisition.

#### Memory
Powershell has a configuration option to restrict the amount of memory available in a shell. This value is called MaxMemoryPerShellMB, and depending on Powershell version may be set in both Shell and Plugin WSMan configurations. In Powershell 2.0, the default is 150MB, which will likely need to be increased or turned off for custom Live Response mode content over WinRM. As later versions of Powershell have been released, the default values have risen appropriately for most WinRM use, for example in 3.0 MaxMemoryPerShellMB = 1024, multiples above required memory - even for badly written custom content.

To view this setting locally<br>
`Get-Item WSMan:\localhost\Shell\MaxMemoryPerShellMB`<br>
`Get-Item WSMan:\localhost\Plugin\Microsoft.PowerShell\Quotas\MaxMemoryPerShellMB`

To edit this setting locally<br>
`Set-Item WSMan:\localhost\Shell\MaxMemoryPerShellMB -Value 1024 -Force`<br>
`Set-Item WSMan:\localhost\Plugin\Microsoft.PowerShell\Quotas\MaxMemoryPerShellMB -Value 1024 -Force`

The simplest approach is to deploy WinRM via Group policy and configure these settings via GPO or logon script. For manual intervention, [Invoke-MaxMemory](https://github.com/mgreen27/Invoke-LiveResponse/blob/master/Content/Ancillaries/Invoke-LiveResponse-Ancilaries.ps1#L95) will connect via WinRM and turn off this setting (set to 0). Powershell 2.0 has restrictions in remotely changing WinRM settings, although not ideal from a forensic standpoint, the “–Legacy” switch uses scheduled tasks to force a local configuration change.
![Invoke-MaxMemory](https://mgreen27.github.io/assets/article_images/2018-01-14-Invoke-LiveResponse/05Maxmemory.png)