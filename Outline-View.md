## API / Abstract
* [WorkbenchPart](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.workbench/src/org/jboss/reddeer/workbench/WorkbenchPart.java) / [View](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.workbench/src/org/jboss/reddeer/workbench/view/View.java) / [WorkbenchView](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.workbench/src/org/jboss/reddeer/workbench/view/impl/WorkbenchView.java) 
* implements [ReferencedComposite](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.swt/src/org/jboss/reddeer/swt/reference/ReferencedComposite.java)

## Implementation
* [OutlineView](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.eclipse/src/org/jboss/reddeer/eclipse/ui/views/contentoutline/OutlineView.java)

## Test Implementation
* [OutlineViewTest](https://github.com/jboss-reddeer/reddeer/blob/master/tests/org.jboss.reddeer.eclipse.test/src/org/jboss/reddeer/eclipse/test/ui/views/contentoutline/OutlineViewTest.java)

## Usage
**Instantiate Outline View**
```java
OutlineView outlineView = new OutlineView();
```

**Open Outline View**
```java
outlineView.open();
```

**Collapse All items**
```java
outlineView.collapseAll();
```

**Sort items**
```java
outlineView.sort();
```

**Hide items**
```java
outlineView.hideFields();
outlineView.hideStaticFieldsAndMethods();
outlineView.hideNonPublicMembers();
```