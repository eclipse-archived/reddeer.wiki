## API / Abstract
* Shell / AbstractShell

## Implementation(s)
* DefaultShell
* WorkbenchShell
* QuickFixDialog

## Usage
### DefaultShell
**Look up a shell with title "Preferences"**
```java
Shell preferencesShell = new DefaultShell("Preferences");
```
**Look up a active shell**
```java
Shell activeShell() = new DefaultShell();
```

### WorkbenchShell
Main Eclipse Workbench Shell

**Get title text of workbench shell**
```java
Shell workbenchShell = new WorkbenchShell();
String titleText = workbenchShell.getText();
```

### QuickFixDialog
Quick fix dialog is opened from Eclipse editor. QuickFixDialog is descendant of DefaultShell.

**Select first quick fix in QuickFixDialog**
```java
QuickFixDialog quickFixDialog = new QuickFixDialog();
quickFixDialog.selectFix(0);
```
