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
