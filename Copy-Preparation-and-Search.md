Under the hood, Invoke-LiveResponse leverages a copy preparation function to simplify creating collection content.

A function: Copy-LiveResponse checks for existence of items and builds a hash table of files and folders using Get-ChildItem. This enables generic glob searching on path and filtering using both Get-ChildItem or Powershell's powerful "Where-Object" syntax. 

Depending on mode: Windows API via Copy-Item, or a raw copy via Invoke-ForensicCopy, copies files with fallback to the alternate method if failure.

<div style="text-align: center;"><img src="/assets/article_images/2019-04-07-ILRScriptBuilder/02copyswitches.png" width="700" alt="Copy-LiveResponse: configuration options."/></div>

<div style="text-align: center;"><img src="/assets/article_images/2019-04-07-ILRScriptBuilder/02execution.png" width="700" alt="Example collection: Evidence of Execution."/></div>

![Example raw collection: Event Logs.](/assets/article_images/2019-04-07-ILRScriptBuilder/02forensicmode.png)

Its worthy to note: Copy-LiveResponse leverages the Windows API for search. For basic live response of known files this was decided as the best approach as speed is improved greatly. Permissions searching with this technique does not inhibit results as the script runs as SYSTEM and "Get-ChildItem -Force" typically has complete visibility of even protected files. For NTFS special files or raw disk based search, direct use of Invoke-ForensicCopy is required.  
For reference, I have included an example below:

<div style="text-align: center;"><img src="/assets/article_images/2019-04-07-ILRScriptBuilder/02rawexample.png" width="600" alt="Example collection: NTFS special files"/></div>