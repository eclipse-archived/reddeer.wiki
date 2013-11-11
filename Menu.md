## API / Abstract
* Button / AbstractButton

## Implementation(s)
* ContextMenu
* ShellMenu
* ToolBarMenu

## Usage
### ContextMenu
**Trigger context menu New -> File**
```java
Menu cm = new ContextMenu("New","File");
cm.select();
```
### ShellMenu
**Trigger shell (or workbench) menu Project -> Properties**
```java
Menu cm = new ShellMenu("Project","Properties");
cm.select();
```
### ToolbarMenu
* Note: There is not support for nested toolbar menus yet 

**Trigger ToolBar Search -> File Search**
```java
Menu cm = new ToolBarMenu("Search","File Search");
cm.select();
```
