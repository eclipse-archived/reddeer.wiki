## API / Abstract
* Link / AbstractLink

## Implementation(s)
* DefaultLink

## Usage
**Look up a link with text "RedDeer link"**
```java
Link link = new DefaultLink("RedDeer link");
```
**Get text of the link**
```java
String text = link.getText(); 
```
**Click on the link**
```java
link.click();
```