## API / Abstract
* Spinner / AbstractSpinner

## Implementation(s)
* DefaultSpinner
* LabelledSpinner

## Usage
[[img/.png]]

**Look up a spinner with index 0**
```java
Spinner defaultSpinner = new DefaultSpinner(0);
```
**Look up a spinner with label "First spinner:"**
```java
Spinner labelledSpinner = new LabelledSpinner("First spinner:");
```
**Get current value**
```java
int value = defaultSpinner.getValue();
```
**Set value**
```java
defaultSpinner.setValue(25);
``````