Here's a rough roadmap for how we intend to reach stable version 1.0 in the second half of 2016:

## 0.5.0

- Introduce new cross-editor extensibility model ([proposal](https://github.com/PowerShell/PowerShellEditorServices/issues/81))
- Make further progress on remote language/debugging service access via WebSockets to enable full editing experience on OS X and Linux
- Make strategic improvements to facilitate adoption in the PowerShell ISE Preview
- Introduce basic profile loading support to enable user settings
- Migration to new 'dotnet' project format to enable running PowerShell Editor Services host on Nano Server via CoreCLR (could slip to 0.6.0)
- Start early stages of complete documentation strategy
- Continue improving existing features

## 0.6.0

- Polish new extensibility model based on learnings from initial integration into PowerShell ISE Preview
- Add more features to reach further parity with existing PowerShell ISE PSHost implementation
- Add rough documentation for the use of all features to get user feedback and establish good documentation practices for future feature additions

## 0.7.0

- Start work on remote runspace support to enable use of `Enter-PSSession`
- Continue fleshing out documentation, potentially with documentation website generation

## [More future releases]

- Final refactoring of existing APIs to get them in a state where they can be maintained without breaking changes throughout the 1.x series of releases

## 1.0

- First release with stable APIs which will follow [Semantic Versioning](http://semver.org) going forward