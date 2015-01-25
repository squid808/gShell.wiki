#Most Recent News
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

```PowerShell
help Get-User -Online
```

#OlderNews
No past news! It was all lost during the transition to Github - sorry! But instead of reading oldnews, let's take a moment and reflect...

Ahh, yeah. That's the stuff.
