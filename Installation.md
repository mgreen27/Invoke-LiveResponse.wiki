Download Invoke-LiveResponse and extract into Powershell profile.

##### To import: 
    `Import-Module Invoke-LiveResponse`


##### <br>
    `Get-Help Invoke-LiveResponse -detailed`

##### One liner install: 
    `$url="https://raw.githubusercontent.com/mgreen27/Invoke-LiveResponse/master/Content/Ancillaries/Get-Forensicating.ps1";[Net.ServicePointManager]::SecurityProtocol = "tls12, tls11, tls";$WebClient=(New-Object System.Net.WebClient);$WebClient.Proxy=[System.Net.WebRequest]::GetSystemWebProxy();$WebClient.Proxy.Credentials=[System.Net.CredentialCache]::DefaultNetworkCredentials;Invoke-Expression $WebClient.DownloadString($url)`<br>
(if you trust me... running code on the internet can lead to trouble)
***

***

***
