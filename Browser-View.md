## API / Abstract
* [WorkbenchPart](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.workbench/src/org/jboss/reddeer/workbench/WorkbenchPart.java) / [View](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.workbench/src/org/jboss/reddeer/workbench/view/View.java) / [WorkbenchView](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.workbench/src/org/jboss/reddeer/workbench/view/impl/WorkbenchView.java)
* implements [ReferencedComposite](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.swt/src/org/jboss/reddeer/swt/reference/ReferencedComposite.java)

## Implementation
* [BrowserView](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.eclipse/src/org/jboss/reddeer/eclipse/ui/browser/BrowserView.java)

## Test Implementation
* [BrowserViewTest](https://github.com/jboss-reddeer/reddeer/blob/master/tests/org.jboss.reddeer.eclipse.test/src/org/jboss/reddeer/eclipse/test/ui/browser/BrowserViewTest.java)

## Usage
**Instantiate BrowserView**
```java
BrowserView browserView = new BrowserView();
```

**Open Browser View**
```java
browserView.open();
```

**Open URL in Browser**
```java
browserView.openPageURL("http://www.jboss.org");
```

**Navigate**
```java
browserView.back();
browserView.forward();
```

**Refresh Page**
```java
browserView.refreshPage();
```

**Get URL of opened page**
```java
browserView.getPageURL();
```

**Get text of opened page**
```java
browserView.getText();
```