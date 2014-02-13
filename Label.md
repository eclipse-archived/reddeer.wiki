## API / Abstract
* Label / AbstractLabel

## Implementation(s)
* DefaultLabel

## Usage
### DefaultLabel

**Lookup for a label with text "Name:"**
```java
Label label = new DefaultLabel("Name:");
```
**Check if label is visible**
```java
boolean isVisible = label.isVisible(); 
```

**Get text of label with index 0**
```java
Label label = new DefaultLabel(0);
String text = label.getText();
```
