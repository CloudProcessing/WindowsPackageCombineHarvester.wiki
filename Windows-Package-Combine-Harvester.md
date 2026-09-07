A PowerShell tool for reviewing removable Appx package bundles, actively tested on Windows 10, Windows 11, and supported Windows
Server releases through Windows Server 2025, written in PowerShell 5.1 for compatibility reasons.
It enumerates all removable Appx Packages (Microsoft.Windows.Appx.PackageManager.Commands.AppxPackage)
combining them in a bundle with the same name, together with the corresponding
Appx Provisioned Package (Microsoft.Dism.Commands.AppxPackageObject) if one exists.
Packages of different architecture within a bundle are being grouped by the same version and sorted in descending version order,
showing you current and outdated package versions, and in this case providing you the choice to make the decision to remove
outdated packages only, or the whole bundle.
The script should be run with administrative rights.
***
You may use some switches, that can be combined:
### ``.\wpch.ps1 -log``
- creates the log file in ``%PUBLIC%\Desktop`` so you can immediately check it
### ``.\wpch.ps1 -verbose``
- displays additional details for each object, for better decision making
### ``.\wpch.ps1 -list``
- to list all bundles without deleting anything
### You may want to uncomment some of these lines to make switch parameters permanent:
![Parameters](https://github.com/CloudProcessing/WindowsPackageCombineHarvester/blob/0346dbff2ea079fc214be032f0cfb5644620ea87/img/260907231023.jpg)
***
In other words, check if your PowerShell session runs with Administrator rights. Check if you're able to run unsigned powershell scripts,
``Get-ExecutionPolicy``
If you can't,
``Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser -Force``
Run the script ``.\wpch.ps1``, you will see that you can browse the software bundles one-by-one with the ``Enter`` key, You will be offered to remove outdated versions only when such option is available, or remove the whole bundle anyway. Each step you may enter ``Space`` and press ``Enter`` to skip browsing and proceed to the final confirmation stage. Each time you select anything to remove, you would see the actual updated list of chosen objects. Only at the final stage the the complete removal list is displayed to you the last time, with the following choice to remove all chosen packages, or cancel. Generally it's pretty much safe, until you know what you're actually doing. If some significant packages are removed, you may lose essential data, or put yourself in front of the fact that you have to reinstall the whole operating system. At the same time a lot of systems administrators would appreciate to remove unwanted bloatware or someone's package bundles from their systems - and this script conveniently makes it possible on various Windows platforms and versions. After many experiments I have decided not to maintain any ``blacklist`` or ``whitelist`` of potential bloatware package bundles, it's useless and unpredictable - it depends on the system, and the person too. You must maintain the removal list in your own mind, and be responsible for the actions you perform. This script, run as ``.\wpch.ps1 -log -list`` will help you understand with no risk, how your software is really organized, and how many outdated packages have you got. Removing outdated packages only is generally a harmless operation. If you're not sure about the consequences of the removal, make the whole drive backup copy before proceeding. One more advice, run ``.\wpch.ps1 -log -verbose -list`` and discuss the result with your best friends - that would really help you making the right decision.

### You may want to comment these lines to play with the script to learn how to use it better, without harming your system.
![Harmful](https://github.com/CloudProcessing/WindowsPackageCombineHarvester/blob/7df0db0fa3ec494ca0c77ea0fbdf677510671395/img/260907235342.jpg)
