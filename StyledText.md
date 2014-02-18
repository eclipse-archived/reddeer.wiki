## API
* StyledText

## Implementation(s)
* DefaultStyledText

## Usage
### DefaultStyledText
[[img/StyledText.png]]

**Look up a styled text with index 0**
```java
StyledText styledText = new StyledText(0);
```

**Look up a styled text with text "This is a styled text"**
```java
StyledText styledText = new StyledText("This is a styled text");
```
**Get text value of styled text**
```java
String text = styledText.getText();
```
**Get tool tip text of styled text**
```java
String tooltip = styledText.getToolTipText();
```
**Set text to "Some styled text"**
```java
styledText.setText("Some styled text");
```
**Insert styled text "More styled text" to line 2 and column 1**
```java
styledText.insertText(2, 1, "More styled text");
```
