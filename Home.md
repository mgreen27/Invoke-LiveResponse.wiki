The current scope of [Invoke-LiveResponse](https://mgreen27.github.io/posts/2018/01/14/Invoke-LiveResponse.html) is a live response tool for targeted collection. There are two main modes of use in Invoke-LiveResponse and both are configured by a variety of command line switches.

### [ForensicCopy](ForensicCopy) 
* Copy artefacts for parsing and analysis in Raw or Windows API mode
* Reflectively loads Powerforensics onto target machine to enable raw disk access.
* WinPMem for memory support
* Modular scrtipblock based configuration enabling simple expandability

### [LiveResponse](LiveResponse) 
* Inspired by the Kansa Framework, LiveResponse mode will execute any Powershell scripts placed inside a content folder.
* Results consist of the standard out from the executed content, redirected from the collection machine to a local Results folder as ScriptName.txt.
* The benefit of this method is the ability to operationalise new capability easily by dropping in new content with desired StdOut.

#### Can be run:
* Over WinRM (original use)
* Locally by leveraging the -WriteSctiptBlock -LocalOut:$True switches to build a local collection script.
* Invoke-LiveResponse supports Powershell 2.0 targets and above (excluding custom content)