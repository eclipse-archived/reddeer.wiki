RedDeer User Guide is under construction now!

## Getting started
* [[RedDeer Installation | Installation]]
* [[RedDeer architecture | RedDeer-architecture]]
* [[Test execution of imported examples | Test-execution-of-imported-examples]]
* [[Write and run your first minimal functional test | Write-and-run-your-first-minimal-functional-test]]
* [[Write your own RedDeer API for your tests | Write-you-own-RedDeer-API-for-your-tests]]
* [[Everything you want to know about requirements | Requirements]]
* [[Write minimal requirement extension | Write-minimal-requirement ]]
* [[Write complex requirement with own schema| Write-complex-requirement-with-own-schema]]
* [[How to run Red Deer tests in a Jenkins Environment| How-to-run-Red-Deer-tests-in-a-Jenkins-Environment]]
* [[RedDeer Execution parameters | RedDeer-execution-parameters ]]

## Simplified reference guide
### JUnit
This provides runners and configuration support for your functional tests 
* [[Suite | RedDeerSuite]]
* [[Configurations | Tests-configuration]]
* [[Running tests | Running-RedDeer-tests]]
* [[JUnit test extensions | JUnit-test-extensions]]
* [[Parameterized tests | Parameterized-tests ]]
* [[Conditional running of tests | Conditional-Running-of-Tests]]

### Fundamentals
This section provides basic understanding of basic building stones of low-level RedDeer
* [[ Matchers | Matchers ]]
* [[ Conditions | Conditions ]]
* [[ Exceptions | Exceptions ]]
* [Waits and timeouts](Waits-and-timeouts)
* [Platform specifics](Platform-specifics)

### Low-Level API (SWT Layer)
This API is usable for building your own RedDeer API for 3rd party plugins or for unsupported Eclipse UI parts
#### Supported widgets
* [[Button]]
* [[CLabel]]
* [[Combo]]
* [[CTabItem]]
* [[ExpandBar]]
* [[InternalBrowser]]
* [[Label]]
* [[Link]]
* [[List]]
* [[Menu]]
* [[ProgressBar]]
* [[Scale]]
* [[Shell]]
* [[Spinner]]
* [[StyledText]]
* [[TabItem]]
* [[Table]]
* [[Text]]
* [[ToolBar]]
* [[ToolItem]]
* [[Tree]]
* [[TreeItem]]

### JFace Abstracts
This provides basic abstract for writing specific implementations of:
* [Import/Export Wizards](Import-and-Export-Wizards)
* [New Wizards](New-Wizards)

### Hi-Level API (Eclipse Layer)
This is key API for building functional tests by using RedDeer 
* [[Wizards]]
  * [[New File]]
  * [[New Java Class Wizard]]
  * [[New Java Project Wizard]]
  * [[Project Import]]
* [[Views]]
  * [Package Eplorer](Package-Explorer)
  * [Project Explorer](Project-Explorer)
  * [Browser View](Browser-View)
  * [Console View](Console-View)
  * [Problems View](Problems-View)
  * [Outline View](Outline-View)
  * [Error Log View](Error-Log-View)
  * [Servers View](Servers-View)
  * [Result View / SQL Results View ] (Result View-(SQL-Results))
* [[Preferences and Properties]] 
  * [Runtime Preferences](Runtime-Preferences)
* [[Database Connection Profiles]]
* [[SecureStorage]]
* [[Project and Project items | Projects-and-Project-items]]
* [[Custom Project|Custom-Project]]
* [[Editors]]
* [[Interceptors | Handling-around-syncExec-with-Interceptors]]

### Test Requirement extensions
* [Basic-test-requirement-extensions](Basic-test-requirement-extensions) (Clean workspace, Open perspective)
* [[ Server Requirement extension | https://github.com/jboss-reddeer/reddeer/wiki/Server-Requirement-Extension ]]
* [[ Database Requirement extension | https://github.com/jboss-reddeer/reddeer/wiki/Database-Requirement-Extension ]]

### RedDeer UI Tooling
RedDeer provides UI tooling for more comfortable running and generating RedDeer tests and projects
* [[RedDeer Project Wizard | RedDeer-Project-Wizard]]
* [[RedDeer Test Case Wizard | RedDeer-Test-Case-Wizard]]
* [[RedDeer Runner | RedDeer-Runner]]
* [[RedDeer Spy View | RedDeer-Spy-view]]
* [[RedDeer GEF Spy View | RedDeer-GEF-Spy-view ]]
* [[RedDeer Log Parser | RedDeer-Log-Parser]]

### Other topics
* [[Capturing screenshots | Custom-screenshot-capturing]]
* [[ User Profile | User-Profile ]]
* [[RedDeer Log Collector | Log-Collector]]
* [[RedDeer logging | RedDeer-logging-system]]
* [[Debugging RedDeer | Debugging-RedDeer ]]
* [[Howto build RedDeer  | Building-RedDeer]]
* [[Set plugin preference prior Eclipse start | Set-plugin-preference-prior-Eclipse-start]]
* [[How to update snippets and examples | How-to-update-snippets-and-examples]]