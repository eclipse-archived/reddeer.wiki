## API / Abstract
* Text / AbstractText

## Implementation(s)
* DefaultText
* Labeled Text

## Usage
### DefaultText
[[img/DefaultText.png]]

**Look up a text with index 0**
```java
Text defaultText = new DefaultText(0);
```
**Look up a text with text value "text"**
```java
Text defaultText2 = new DefaultText("text");
```

### LabeledText
[[img/LabeledText.png]]

**Look up a text with label "Text label"**
```java
Text labeledText = new LabeledText("Text label");
```

### Shared functionality
**Get text value of the text**
```java
String text = defaultText.getText();
```
**Get tool tip text of the text**
```java
String text = labeledText.getToolTipText();
```
**Set text to value "Some text"**
```java
defaultText.setText("Some text");
```
