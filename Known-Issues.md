#Known Issues you may want to know about

###Issue with Multidomain support
There is currently a reported issue with Multidomain support where it doesn't work. At all.

###Issue with Multidomain parameter showing up where it doesn't belong.
There is currently an issue where the Multidomain parameter is showing up in cmdlets where it doesn't belong, like Get-GAUserProperty.

###Issue with MaxResults showing up in Cmdlets where it has no business.
There is currently an issue where the MaxResults parameter is showing up in cmdlets where it doesn't belong, like Get-GAUserProperty.

###Issue with some Cmdlets not having full built-in Help Text.
Some Cmdlets do not yet have full help text that can be displayed when using Get-Help. This is due to my not filling it all out yet. Please use the help here on the Git Wiki instead.

###Issue with Get-GAUserProperty not requiring either a UserName or a GShellUserObject
If you don't supply a UserName or GShellUserObject when using Get-GAUserProperty the wrong kind of error will be thrown.

###Issue preventing the full removal of all GAUserProperties of a certain type.
When using Remove-GAUserProperty, it is currently impossible completely clean out an extended property type. This is due to a bug in the underlying API that prevents null values from being processed despite the null values being needed to delete the property. For more information, see the link in the warning of [[Remove-GAUserProperty|Remove-GAUserProperty]].


#Have you found a New Issue?
Please head over to the [Issues Page](https://github.com/squid808/gShell/issues) and let me know!

###Note:
If your issue is not something that can be fixed by me changing some code or if you have any questions, please consider reaching out to me or the community in the [[Discussion Groups|Discussion-Groups]].
