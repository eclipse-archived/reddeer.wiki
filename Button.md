## API / Abstract
* Button / AbstractButton

## Implementation(s)
* PushButton
* CheckBox
* RadioButton
* ToggleButton

## Usage
### PushButton
[[img/PushButton.png]]

**Look up a push button with text "Apply"**
```java
Button pushButton = new PushButton("Apply");
```
**Click a button**
```java
pushButton.click(); 
```
**Short notation**
```java
new PushButton("Apply").click();
```

### CheckBox
[[img/CheckBox.png]]

**Look up a check box with text "Confirm"**
```java
CheckBox checkBox = new CheckBox("Confirm");
```
**Check if check box is checked**
```java
boolean isChecked = checkBox.isChecked(); 
```
**Set check box to checked**
```java
checkBox.toggle(true);
```
### RadioButton
[[img/RadioButton.png]]

**Look up a radio button with text "Radio1"**
```java
RadioButton radioButton = new RadioButton("Radio1");
```
**Check if radio button is selected**
```java
boolean isSelected = radioButton.isSelected();
```
**Select radio button**
```java
radioButton.toggle(true);
```

### ToggleButton
[[img/ToggleButton.png]]

**Look up a toggle button with text "ToggleButton"**
```java
ToggleButton toggleButton = new ToggleButton("ToggleButton");
```
**Check if toggle button is checked**
```java
boolean isChecked = toggleButton.isSelected();
```
**Check toggle button**
```java
togggleButton.toggle(true);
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