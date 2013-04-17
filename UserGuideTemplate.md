These are basic rules for RedDeer user guide (https://github.com/jboss-reddeer/reddeer/wiki/User-Guide)

## General Rules
* from simple to complex
* example driven, for API specific there is javadoc
* for complete API there is javadoc
* use formatting, images
* well structured, API, Implementations,
* use code hightlight and blocks
* keep page short, if growing split it into more
* from basic and simpel usage to comples
* when done add link to userguide doc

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