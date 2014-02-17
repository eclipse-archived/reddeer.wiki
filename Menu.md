## API / Abstract
* Menu / AbstractMenu

## Implementation(s)
* ContextMenu
* ShellMenu
* ToolBarMenu

## Usage
### ContextMenu
[[img/ContextMenu.png]]

**Open context menu New -> File**
```java
Menu contextMenu = new ContextMenu("New","File");
contextMenu.select();
```
### ShellMenu
**Open shell (or workbench) menu Window -> Preferences**
```java
Menu shellMenu = new ShellMenu("Window", "Preferences);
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
