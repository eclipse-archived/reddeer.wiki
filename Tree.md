## API / Abstract
* Tree / AbstractTree

## Implementation(s)
* DefaultTree

## Usage
### DefaultTree
[[img/Tree.png]]

**Look up a tree**
```java
Tree tree = new DefaultTree();
```
**Get all tree items**
```java
List<TreeItem> items = tree.getAllItems();
```
**Select tree items item1 and item2**
```java
tree.selectItems(item1, item2);
```
**Unselect all items**
```java
tree.unselectAllItems();
```