# Basic rules writing RedDeer User Guide

When you received task to create wiki User Guide section , it refers to pages under User Guide wiki page (https://github.com/jboss-reddeer/reddeer/wiki/User-Guide)

These are basic rules and principles that good user wiki section page should fulfill:
* example driven, for API specific there is javadoc 
* from simple to complex - start with simple examples 
* use syntax formatting and images when referring to somthing that can be shown visually
* start with simple introduction (API and usage) and  follow with examples
* note possible issues there and unsupported scenarios
* if page grows please split it into multiple documents so it user can find particular information 
* if referring to real example doc should link to existing code in org.jboss.reddeer.examples
quickly directly from main UserGuide page
* when it's finish please update main UserGuide wiki page


# Possible general example
Some Example of API usage how it can be structured

## API / Abstract
* Interface / Abstract

## Implementation(s)
* Impl1
* Impl2
* Impl3

## Usage
### Implementation
image
[[img/swt-buttons.png]]

**Lookup for ...."**
```java
// code
```
**Operation1**
```java
// operation code
```
**Short notation**
```java
// code
```

# Specific wiki page (just the beginning)

See example below, go from simple to more complex, add whatever details that are important, focus mainly on examples with comments

## API / Abstract
* Button / AbstractButton

## Implementation(s)
* PushButton
* CheckButton
* RadioButton

## Usage
### Implementation
image
[[img/swt-buttons.png]]

**Lookup for a button with text "Apply"**
```java
Button b = new PushButton("Apply");
```
**Click a button**
```java
b.click(); 
```
**Short notation**
```java
new PushButton("Apply").click();
```