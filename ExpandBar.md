## API / Abstract
* ExpandBar / AbstractExpandBar

## Implementation(s)
* DefaultExpandBar

## Usage
### DefaultExpandBar
[[img/ExpandBar.png]]

**Look up a ExpandBar with index 0**
```java
ExpandBar expandBar = new DefaultExpandBar(0);
```
**Get expand bar items**
```java
List<ExpandBarItem> items = expandBar.getItems();
```
**Expand all items**
```java
expandBar.expandAll();
```
**Collapse all items**
```java
expandBar.collapseAll();
```
**Get count of items**
```java
int count = expandBar.getItemsCount();
```