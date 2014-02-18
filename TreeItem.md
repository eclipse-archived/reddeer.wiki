## API / Abstract
* TreeItem / AbstractTreeItem

## Implementation(s)
* BasicTreeItem
* DefaultTreeItem

## Usage
### DefaultTreeItem
**Look up a tree item with index 2**
```java
TreeItem defaultTreeItem = new DefaultTreeItem(2);
```
**Look up a tree item with tree index 5 and path ParentItem -> ChildrenItem**
```java
TreeItem defaultTreeItem2 = new DefaultTreeItem(5, "ParentItem", "ChildrenItem");
```
**Select tree item**
```java
defaultTreeItem.select();
```
**Find out if tree item is selected**
```java
defaultTreeItem.isSelected();
```
**Get text of the tree item**
```java
String treeItemText = defaultTreeItem.getText();
```
**Get path to the tree item**
```java
String[] path = defaultTreeItem2.getPath();
```
**Expand tree item if it is not expanded yet**
```java
defaultTreeItem.expand();
```
**Find out if tree item is expanded**
```java
defaultTreeItem.isExpanded();
```
**Collapse tree item if it is expanded**
```java
defaultTreeItem.collapse();
```
**Get direct descent of the given item with text "ChildrenItem"**
```java
defaultTreeItem.getItem("ChildrenItem");
```
**Double click on the tree item**
```java
defaultTreeItem.doubleClick();
```