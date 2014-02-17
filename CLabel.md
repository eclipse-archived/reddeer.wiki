## API / Abstract
* CLabel / AbstractCLabel

## Implementation(s)
* DefaultCLabel

## Description
CLabel is custom Eclipse label which supports alligned images and text.

## Usage
### DefaultCLabel
[[img/CLabel.png]]

**Look up a CLabel**
```java
CLabel cLabel = new DefaultCLabel();
```
**Get CLabel text**
```java
String text = cLabel.getText(); 
```
**Short notation**
```java
String text = new DefaultCLabel().getText();
```