## API / Abstract
* ToolItem / AbstractToolItem

## Implementations
### DefaultToolItem
This class could be used for any ToolItem. It contains whole set of constructors to provide enough power to find any ToolItem you need. For more info see [Usage](##Usage).
### ViewToolItem
This class is specialization of DefaultToolItem. This class is searching for ToolItem inside currently active and focused [ViewToolBar](ToolBar). If there is no acitve View, exception is thrown.
## Usage
### DefaultToolItem
**Look up ToolItem with tooltip "New" inside Workbench**
```java
ToolItem toolItem = new DefaultToolItem(new WorkbenchShell(), "New");
```
**Look up second ToolItem inside Workbench matching regular expression "Run.*"**
```
ToolItem toolItem = new DefaultToolItem(new WorkbenchShell(), 1,
				new WithTooltipTextMatcher(new RegexMatcher("Run.*")));
```
### ViewToolItem
**Look up tool item with tooltip "Sort" in Outline view**
```java
View outlineView = new OutlineView();
outlineView.open();
ToolItem toolItem = new ViewToolItem("Sort");
```
