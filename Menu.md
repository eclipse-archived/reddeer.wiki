## API / Abstract
* Menu / AbstractMenu

## Implementation(s)
* ContextMenu
* ShellMenu
* ToolBarMenu

## Usage
### ContextMenu
[[img/ContextMenu.png]]

**Open context menu Open in New Window**
```java
Menu contextMenu = new ContextMenu("Open in New Window");
contextMenu.select();
```
### ShellMenu
**Open shell (or workbench) menu Window -> Preferences**
```java
Menu shellMenu = new ShellMenu("Window", "Preferences");
shellMenu.select();
```
### ToolbarMenu
[[img/ToolbarMenu.png]]

* Note: There is not support for nested toolbar menus yet 

**Trigger Toolbar Search -> File Search**
```java
Menu toolbarMenu = new ToolbarMenu("Search","File Search");
toolbarMenu.select();
```
