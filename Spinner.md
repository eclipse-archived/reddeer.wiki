## API / Abstract
* Spinner / AbstractSpinner

## Implementation(s)
* DefaultSpinner
* LabelledSpinner

## Usage
### DefaultSpinner
[[img/Spinner.png]]

**Look up a spinner with index 0**
```java
Spinner defaultSpinner = new DefaultSpinner(0);
```

### LabeledSpinner
[[img/Spinner.png]]

**Look up a spinner with label "First spinner:"**
```java
Spinner labeledSpinner = new LabeledSpinner("First spinner:");
```

### Shared functionality
**Get current value**
```java
int value = defaultSpinner.getValue();
```
**Set value**
```java
defaultSpinner.setValue(25);
``````