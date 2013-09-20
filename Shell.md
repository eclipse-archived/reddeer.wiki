## API / Abstract
* Shell / AbstractButton

## Implementation(s)
* DefaultShell
* WorkbenchShell

## Usage
### DefaultShell
**Lookup for a shell with title "Preferences"**
```java
Shell b = new DefaultShell("Preferences");

### WorkbenchShell
**Get title text of workbench Shell**
```java
Shell wbs = new WorkbenchShell();
String titleText = wbs.getText();
```