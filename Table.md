## API / Abstract
* Table / AbstractTable

## Implementation(s)
* DefaultTable

## Usage
### DefaultTable
[[img/Table.png]]

**Look up a table**
```java
Table table = new DefaultTable();
```
**Select table item in first row**
```java
table.select(0);
```
**Select table items in rows 1 and 3**
```java
table.select(0,2);
```
**Check if table contains item with text Item1**
```java
boolean containsItem1 = table.containsItem("Item1");
```
**Get table item from second row**
```java
TableItem item1 = table.getItem(1);
```
**Get all table items**
```java
List<TableItem> allItems = table.getItems();
```
**Select all table items**
```java
table.selectAll();
```