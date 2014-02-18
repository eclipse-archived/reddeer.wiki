## API / Abstract
* Text / AbstractText

## Implementation(s)
* DefaultText
* Labeled Text

## Usage
### DefaultText
[[img/.png]]

**Look up a text with index 0**
```java
Text defaultText = new DefaultText(0);
```

**Look up a text with text value "text"**
```java
Text defaultText2 = new DefaultText("text");
```
**Get text of the default text**
```java
String text = defaultText.getText();
```
**Get tool tip ext of the default text**
```java
String text = defaultText2.getToolTipText();
```
**Set text to value "Some text"**
```java
defaultText.setText("Some text");
```

### LabeledText
[[img/.png]]

**Look up a text with label "Text label"**
```java
Text labeledText = new LabeledText("Text label");
```