## API / Abstract
* Shell / AbstractButton

## Implementation(s)
* DefaultShell
* WorkbenchShell
* QuickFixDialog extends DefaultShell

## Usage
### DefaultShell
Usually any shell 
**Lookup for a shell with title "Preferences"**
```java
Shell b = new DefaultShell("Preferences");
```
### WorkbenchShell
Main Eclipse Workbench Shell
**Get title text of workbench Shell**
```java
Shell wbs = new WorkbenchShell();
String titleText = wbs.getText();
```
### QuickFixDialog
Quick fix dialog obtained by invoking quick fix in Eclipse editor
**Select first quick fix in QuickFixDialog**
```java
QuickFixDialog qfd = new QuickFixDialog();
qfd.selectFix(0);
```
