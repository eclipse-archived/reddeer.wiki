## API / Abstract
* List / AbstractList

## Implementation(s)
* DefaultList

## Usage
### DefaultList
[[img/List.png]]

**Look up a list with index 0**
```java
List list = new DefaultList(0);
```
**Get all items of the list**
```java
String[] items = list.getListItems();
```
**Select items with index 0 and 1**
```java
list.select(0, 1);
```
**Select item with text Item 2**
```java
list.select("Item 2");
```
**Clear selection of items**
```java
list.deselectAll();
```