## API / Abstract
* Button / AbstractButton

## Implementation(s)
* PushButton
* CheckButton
* RadioButton

## Usage
### PushButton
[[img/swt-buttons.png]]

**Lookup for a button with text "Apply"**
```java
Button b = new PushButton("Apply");
```
**Click a button**
```java
b.click(); 
```
**Short notation**
```java
new PushButton("Apply").click();
```