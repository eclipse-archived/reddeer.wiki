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

**Look up a push button with text "Push Button 1"**
```java
Button pushButton = new PushButton("Push Button 1");
```
**Click a button**
```java
pushButton.click(); 
```
**Short notation**
```java
new PushButton("Push Button 1").click();
```

### CheckBox
[[img/CheckBox.png]]

**Look up a check box with text "Checkbox 0"**
```java
CheckBox checkBox = new CheckBox("Checkbox 0");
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

**Look up a radio button with text "Radio Button 0"**
```java
RadioButton radioButton = new RadioButton("Radio Button 0");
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

**Look up a toggle button with text "Toggle Button1"**
```java
ToggleButton toggleButton = new ToggleButton("Toggle Button1");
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