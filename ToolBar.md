## API / Abstract
* ToolBar / AbstractToolBar

## Implementation(s)
* ShellToolBar
* ViewToolBar

## Usage
### ShellToolBar
**Look up a shell toolbar in Preferences shell"**
```java
Shell preferencesShell = new DefaultShell("Preferences");
ToolBar shellToolbar = new ShellToolBar();
```
### ViewToolBar
**Look up a toolbar in Outline view **
```java
View outlineView = new OutlineView();
outlineView.open();
ToolBar viewToolbar = new ViewToolBar();
```
