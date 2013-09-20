## API / Abstract
* ToolBar / AbstractToolBar

## Implementation(s)
* ShellToolBar
* ViewToolBar

## Usage
### ShellToolBar
**Lookup for Shell Toolbar in Preferences shell"**
```java
Shell s = new DefaultShell("Preferences")
ToolBar t = new ShellToolbar();

```
### ViewToolBar
**Lookup for ToolBar in Outline View **
```java
View ov = new OutLineView();
ov.open();
ToolBar t = new ViewToolBar();
```
