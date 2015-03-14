#Most Recent News
###2015/03/13 - gShell [[v.0.0.6.0 Released|Downloads]]!
And what a release it is! The biggest news of this release is that gShell is now available for .Net developers and PowerShell users alike! All the power of the gShell authentication system bundled up in a tidy package, allowing you to make API calls in as little as three lines. Check out the [[DotNet Guide|Dotnet-Guide]] for more info on that.

Almost as big is the addition of the FULL [Reports API](https://developers.google.com/admin-sdk/reports/) - it's a great addition of the following Cmdlets:
- [[Get-GRepActivity]]
- [[Watch-GRepActivity]]
- [[Stop-GRepChannel]]
- [[Get-GRepCustomerUsageReport]]
- [[Get-GRepUserUsageReport]]

These Cmdlets have been fairly tested as best as I can muster, but there are likely to be little bugs here and there. Again, if you find any please let me know

Furthermore, the following Cmdlets have been updated or changed:
- [[Set-GAUser]]: A new parameter, -OrgUnitPath, has been added to allow moving users around between Google Org Units.
- [[Get-GAGroup]]: A new paramater, -UserName, has been added to allow retrieving all groups for one user.

Another biggish change is the removal of all [[Caching]]-related Cmdlet parameters. It was something silly I had added thinking it would be useful, but in reality it just confuscated everything and replaced an already existing PoSh staple - a variable (duh).

Finally, I've removed the GADrive cmdlets for now. Based on the restructuring of the underlying code and the way they were set up, I have decided to scrap those for now and they will reappear at a later time in a better format. If you really really need them, use a previous version. Sorry!

Find this release on the [[Downloads]] page.

Enjoy!



#OlderNews
###2015/01/19 - gShell v.0.0.5.0 Released!
In this release, a few bugs have been worked out and some new functionality has been added. In addition, the project has been moved from Google Code to Github.

#####Bugs Fixed
- The issue affecting retrieval of more than one page of results has been resolved.
- The issue affecting retrieval of all user aliases and group members has been resolved.

#####New Additions
A handful of *GAUserProperty cmdlets have been added to help with the non-standard 'extra' information that can be added to a Google Apps user. The Cmdlets added are:
- [[Get-GAUserProperty]]
- [[New-GAUserProperty]]
- [[New-GAUserPropertyCollection]]
- [[Remove-GAUserProperty]]

For more information on how to use these Cmdlets, see the page on [[Working with User Properties|Working-With-User-Properties]].

In addition, the installer has been re-tuned so that the machine.config file no longer has to be touched! Yay being safe!

Finally, each Cmdlet has been outfitted to use the online help feature. When using it, your primary browser will open to the appropriate wiki page. For instance:

```powerShell
help Get-User -Online
```

###2015/01/19
No past news! It was all lost during the transition to Github - sorry! But instead of reading oldnews, let's take a moment and reflect...

Ahh, yeah. That's the stuff.


######Edited: 3/13/2015
