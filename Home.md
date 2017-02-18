**Welcome to the Windows PowerShell profile wiki!**

For more detailed descriptions of the customizations follow the links below:
- [Key bindings](https://github.com/gkantsidis/WindowsPowerShell/wiki/Key-Bindings):
  These are done using [PSReadLine](https://www.powershellgallery.com/packages/PSReadline),
  [source code](https://github.com/lzybkr/PSReadLine).
- [Output customizations](https://github.com/gkantsidis/WindowsPowerShell/wiki/Out-Default-Customization)

Information about external modules:
- [PowerShell Community Extensions](https://pscx.codeplex.com/): Plenty of useful commands
- [PowerShell Cookbook](https://www.powershellgallery.com/packages/PowerShellCookbook):
  It contains some useful commands (e.g. `Invoke-ElevatedCommand), and some very advanced commands.
  A few commands seem to be brittle, and do not work (e.g. `Search-Bing`).
- [PowerShell Git](http://dahlbyk.github.io/posh-git/): A number of useful git related commands, e.g. `Get-GitStatus`.
  Is also defines a version of the prompt that displays the status of the current repository. However, I have found that
  to be slow, and don't use it. It can be re-enabled with `Set-GitPrompt` (and `Set-NormalPrompt` to go back to the
  normal prompt).
- [TypePx](https://github.com/KirkMunro/TypePx): Adds a number of useful extensions to standard types.
- [xUtility](https://www.powershellgallery.com/packages/xUtility) 
  (source: [source](https://github.com/hobelinm/PsxUtility)]: A few interesting commands, such as `Test-AdminRights`
  and `Set-Title`.

