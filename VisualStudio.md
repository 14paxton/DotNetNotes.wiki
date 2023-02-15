# Console
## Package Manager (Nuget)
- Port packages from one project to another
```powershell
Get-Package -ProjectName 'SourceProject\LogicalPath\Source.Project.Name' | ForEach-Object { Install-Package -Id $_.Id -Version $_.Versions -Projectname 'TargetProject\LogicalPath\Target.Project.Name' }
```


***

## Code Formatters
### Native VS options
- [change formatting in vs  settings](https://learn.microsoft.com/en-us/visualstudio/ide/reference/options-text-editor-csharp-formatting?view=vs-2022#formatting-general-page)
- [use an EditorConfigFile](https://learn.microsoft.com/en-us/visualstudio/ide/create-portable-custom-editor-options?view=vs-2019)
### Plugins
- [CSharpier is an opinionated code formatter for c#](https://csharpier.com/docs/About)
- [CSharpier VS plugin](https://marketplace.visualstudio.com/items?itemName=csharpier.csharpier-vscode)
- [Code Maid](https://marketplace.visualstudio.com/items?itemName=SteveCadwallader.CodeMaid)
- [dotnet/format](https://github.com/dotnet/format)

### Linters
- [Jet Brains Resharper](https://www.jetbrains.com/resharper/)
- [SonarLint docs](https://www.sonarsource.com/products/sonarlint/features/)
- [SonarLint Plugin](https://marketplace.visualstudio.com/items?itemName=SonarSource.SonarLintforVisualStudio2022)
