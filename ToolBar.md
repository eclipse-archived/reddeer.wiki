This component represents one ToolBar. Due to some restrictions, implementation is separated to two classes: DefaultToolBar and ViewToolBar.

Note, that there is basically nothing to do with ToolBars except using it as ReferencedComposite for searching for [ToolItems](ToolItem) inside desired ToolBar.

## API / Abstract
* ToolBar / AbstractToolBar

## Implementations
### DefaultToolBar
This class should be used for  all tool bars except View tool bars. It contains set of all constructors including ```public DefaultToolBar(ReferencedComposite rc, int index)``` for searching inside of some composite (for example Editor or whole WorkbenchShell).

### ViewToolBar
This class should be used if you want to access ViewToolBar ([eclipse documentation](http://help.eclipse.org/luna/index.jsp?topic=%2Forg.eclipse.platform.doc.user%2Freference%2Fref-4.htm)).

## Usage
### DefaultToolBar
**Look up first toolbar in Preferences shell"**
```java
Shell preferencesShell = new DefaultShell("Preferences");
ToolBar preferencesToolBar = new DefaultToolBar();
```
### ViewToolBar
**Look up a toolbar in Outline view**
```java
View outlineView = new OutlineView();
outlineView.open();
ToolBar viewToolbar = new ViewToolBar();
```
