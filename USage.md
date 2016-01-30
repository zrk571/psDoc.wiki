psDoc is a Powershell Help Document generator.

----
### Usage ###

To generate documentation of your module, simply import your module in a PowerShell command shell and run this script.

Example :

Step 1 : Module 
```
Import-Module MyModuleName
```

Step 2 : Generate documentation
```
.\psDoc.ps1 -moduleName MyModuleName
```

### License ###
Originaly released under [Microsoft Public License (Ms-PL)](https://opensource.org/licenses/MS-PL)