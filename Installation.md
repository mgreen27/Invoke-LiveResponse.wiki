Download Invoke-LiveResponse and extract into Powershell profile.

#### Import:
`Import-Module Invoke-LiveResponse`
<br><br>
#### Help:
`Get-Help Invoke-LiveResponse -detailed`
<br><br><br>
#### One liner install:
On a Powershell 4+ collector machine, assuming you trust me, run the following proxy aware Powershell commands to download then install. The install places both Powerforensics and Invoke-LiveResponse into the running users profile.<br>
`$url="https://raw.githubusercontent.com/mgreen27/Invoke-LiveResponse/master/Content/Ancillaries/Get-Forensicating.ps1";[Net.ServicePointManager]::SecurityProtocol = "tls12, tls11, tls";$WebClient=(New-Object System.Net.WebClient);$WebClient.Proxy=[System.Net.WebRequest]::GetSystemWebProxy();$WebClient.Proxy.Credentials=[System.Net.CredentialCache]::DefaultNetworkCredentials;Invoke-Expression $WebClient.DownloadString($url)`<br>

<br><br><br>
#### WinRM
For remote use, I recommend setting WinRM up via Group policy for simplified deployment across all Powershell versions. Please see the [resource section](Resources) for some good resources and a detailed walkthrough, including a previous post of mine in setting up a lab.

For a quick and dirty install, [Invoke-StartWinRM](https://github.com/mgreen27/Invoke-LiveResponse/blob/master/Content/Ancillaries/Invoke-LiveResponse-Ancilaries.ps1#L1) will turn on PSRemoting and configure appropriate credential configurations on Powershell 3 machines and above. Similarly, [Invoke-StopWinRM](https://github.com/mgreen27/Invoke-LiveResponse/blob/master/Content/Ancillaries/Invoke-LiveResponse-Ancilaries.ps1#L50) may also be used to revert changes. Keep in mind, this will initiate some forensic footprint.
![Invoke-StartWinRM](https://mgreen27.github.io/assets/article_images/2018-01-14-Invoke-LiveResponse/03invoke-startwinrm.png)

 