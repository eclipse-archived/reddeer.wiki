## API / Abstract
* Button / AbstractButton

## Implementation(s)
* PushButton
* CheckButton
* RadioButton
* ToggleButton

## Usage
### PushButton
[[img/swt-buttons.png]]

**Lookup for a push button with text "Apply"**
```java
Button button = new PushButton("Apply");
```
**Click a button**
```java
button.click(); 
```
**Short notation**
```java
new PushButton("Apply").click();
```
## Predefined buttons
There are also some predefined basic eclipse buttons. Whole list of predefined buttons:
* BackButton
* CancelButton
* FinishButton
* NextButton
* NoButton
* OkButton
* YesButton