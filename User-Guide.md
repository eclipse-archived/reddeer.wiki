RedDeer User Guide is under construction now!

## Getting started
* [[RedDeer Installation | Installation]]
* Test execution of imported examples
* Write and run your first minimal functional test
* [[Write your own RedDeer API for your tests | Write-you-own-RedDeer-API-for-your-tests]]
* Write minimal requirement
* Write complex requirement with own schema

## Simplified reference guide
### JUnit
This provides runners and configuration support for your functional tests 
* [[Suite | RedDeerSuite]]
* [[Configurations | Tests-configuration]]
* [[Running tests | Running-RedDeer-tests]]

### Fundamentals
This section provides basic understanding of basic building stones of lo-level RedDeer
* [[ Matchers | Matchers ]]
* [[ Conditions | Conditions ]]
* [[ Exceptions | Exceptions ]]
* [Waits and timeouts](Waits-and-timeouts)
* [Platform specifics](Platform-specifics)

### Lo-Level API (SWT Layer)
This API is usable for building your own RedDeer API for 3rd party plugins or for unsupported Eclipse UI parts
* [[Button]]
* [[CLabel]]
* [[Combo]]
* [[Label]]
* [[Menu]]
* [[Shell]]
* [[TabItem]]
* [[Table]]
* [[ToolBar]]
* [[Tree]]

### JFace Abstracts
This provides basic abstract for writing specific implementations of:
* [Import/Export Wizards](Import-and-Export-Wizards)
* [New Wizards](New-Wizards)

### Hi-Level API (Eclipse Layer)
This is key API for building functional tests by using RedDeer 
* Wizards
  * New Project
  * New File
  * New Java Class Wizard
  * New Java Project Wizard
  * Project Import
* [[Views]]
  * [Package Eplorer](Package-Explorer)
  * [Project Explorer](Project-Explorer)
  * [Browser View](Browser-View)
  * [Console View](Console-View)
  * [Problems View](Problems-View)
  * [Outline View](Outline-View)
  * [Error Log View](Error-Log-View)
  * [Servers View](Servers-View)
* [[Preferences]] 
  * [Runtime Preferences](Runtime-Preferences)
* Database Connection Profiles

* Editors
  * Code completion
  * Quick fix

### Test Requirement extensions
Requirement extensions provides user friendly support for some common operations used in your tests (like prerequisites and specific tasks)
* Clean Workspace

### RedDeer UI Tooling
RedDeer provides UI tooling for more comfortable running and generating RedDeer tests and projects
* RedDeer Project Wizard
* RedDeer Runner
* RedDeer Recorder - not yet included

### Other framework support
* Selenium - not yet included
* GEF - not yet included
* Zest - not yet included

### Other topics
* Maven execution - not yet included
* Howto run RedDeer tests in Jenkins environment
* [[Howto build RedDeer * | Building]]
* Debugging RedDeer

*) needs to be reviewd 