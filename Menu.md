## API / Abstract
* Menu / AbstractMenu

## Implementation(s)
* ContextMenu
* ShellMenu
* ToolBarMenu

## Usage
### ContextMenu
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
* Note: There is not support for nested toolbar menus yet 

**Trigger Toolbar Search -> File Search**
```java
Menu toolbarMenu = new ToolbarMenu("Search","File Search");
toolbarMenu.select();
```
