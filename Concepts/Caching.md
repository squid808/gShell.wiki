#Result Caching in gShell

In previous versions of gShell there were options on some Cmdlets for -Cache and -ForceCacheReload. This has been abandoned in favor of using built-in PowerShell variables and to reduce confusion.

If you need to cache your results, simply add them to a variable:
```powershell
$MyVariable = Get-GAUser -All
```

For more information and a quick starter, see [[PowerShell Basics|PowerShell-Basics]].
