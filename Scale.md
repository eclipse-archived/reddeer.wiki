## API / Abstract
* Scale / AbstractScale

## Implementation(s)
* DefaultScale

## Usage
### DefaultScale
[[img/Scale.png]]

**Look up a scale with index 0**
```java
Scale scale = new DefaultScale(0);
```
**Set focus on the scale**
```java
scale.setFocus();
```
**Get current value**
```java
int current = scale.getSelection();
```
**Get minimum value**
```java
int min = scale.getMinimum();
``````
**Get maximum value**
```java
int min = scale.getMaximum();
``````
**Set value to 100**
```java
scale.setSelection(100);
``````

