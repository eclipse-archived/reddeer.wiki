## API / Abstract
* Browser / AbstractBrowser

## Implementation(s)
* InternalBrowser

## Usage
###InternalBrowser
**Look up a InternalBrowser with label "internal"**
```java
Browser internalBrowser = new InternalBrowser("internal");
```
**Set URL to https://github.com/jboss-reddeer/reddeer**
```java
internalBrowser.setURL("https://github.com/jboss-reddeer/reddeer");
```
**Use browser navigate controls**
```java
internalBrowser.forward();
internalBrowser.back();
internalBrowser.refresh();
```
**Check if page is loaded**
```java
boolean isLoaded = internalBrowser.isPageLoaded();
```