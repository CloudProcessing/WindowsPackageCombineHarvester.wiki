This is a fully working tool, tested on Windows 10/11 and Windows Server versions up to 2025,
written in Powershell 5.1 for compatibility reasons.
It scrolls through all removable Appx Packages (Microsoft.Windows.Appx.PackageManager.Commands.AppxPackage)
combining them in a bundle in case they've got the same name, together with the
respectful Appx Provisioned Package (Microsoft.Dism.Commands.AppxPackageObject) if one exists.
Packages of different architecture within a bundle are being grouped by the same version, and descendingly sorted,
showing you the actual and outdated packages, and in this case providing you the choice to make the decision to remove
outdated packages only, or the whole bundle.
The script should be run with administrative rights.
***
You may use some switches (in any combinations):
``### .\wpch.ps1 -log
- creates the log file in %PUBLIC%\Desktop so you can immediately check it,
as well as it stays there in case you're operating in oobe mode
``### .\wpch.ps1 -verbose
- to expose each object details, for better decision making
``### .\wpch.ps1 -list
- to list all bundles without deleting anything
### You may want to uncomment some of these lines to make switch parameters permanent:
![Parameters](https://github.com/CloudProcessing/WindowsPackageCombineHarvester/blob/0346dbff2ea079fc214be032f0cfb5644620ea87/img/260907231023.jpg)
***
In other words, check if your powershell session runs with Administrator rights. Check if you're able to run unsigned powershell scripts,
``Get-ExecutionPolicy
If you can't,
``Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser -Force



### You may want to comment these lines to play with the script to learn how to use it better, not making any harm to your system.
![Harmful](https://github.com/CloudProcessing/WindowsPackageCombineHarvester/blob/7df0db0fa3ec494ca0c77ea0fbdf677510671395/img/260907235342.jpg)
