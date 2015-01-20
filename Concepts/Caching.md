#Result Caching in gShell

###What is it?
Every time you run a gShell Cmdlet you have to hit the Google Apps server which reduces the daily API usage quota by 1. In an effort to allow users to use the large-result Cmdlets in a more frequently without constantly requesting the same information repeatedly, some Cmdlets such as [[Get-GAUser|Get-GAUser]] or [[Get-GAGroupMember|Get-GAGroupMember]] allow you to store the results in a memory Cache.

For example:
```powershell
Get-GAUser -All -Cache
```

###Forcing the cache to reload
If you have used the cache at least once in your PowerShell session, you may notice that any changes you're pushing to the server are not being reflected when using the Cmdlet you cached. This is because the cache is pulling the information from memory, and not pulling the up-to-date information from the server. In these cases you will want to use the complementary -ForceCacheReload parameter.

For example:
```powershell
Get-GAUser -All -ForceCacheReload
```

###Details
For starters, this is simply a convenience feature for some Cmdlets. If you're comfortable with PowerShell, you may instead want to simply add the results to a variable and use that variable in the future. That way you don't have to worry if something is cached or not.

```powershell
$AllUsers = Get-GAUser -All
foreach ($User in $AllUsers){
  #do things here...
}
```
