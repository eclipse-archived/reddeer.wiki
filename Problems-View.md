## API / Abstract
* [WorkbenchPart](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.workbench/src/org/jboss/reddeer/workbench/WorkbenchPart.java) / [View](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.workbench/src/org/jboss/reddeer/workbench/view/View.java) / [WorkbenchView](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.workbench/src/org/jboss/reddeer/workbench/view/impl/WorkbenchView.java)
* implements [ReferencedComposite](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.swt/src/org/jboss/reddeer/swt/reference/ReferencedComposite.java)

## Implementation
* [ProblemsView](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.eclipse/src/org/jboss/reddeer/eclipse/ui/problems/ProblemsView.java)

## Test Implementation
* [ProblemsViewTest](https://github.com/jboss-reddeer/reddeer/blob/master/tests/org.jboss.reddeer.eclipse.test/src/org/jboss/reddeer/eclipse/test/ui/problems/ProblemsViewTest.java)

## Usage
**Instantiate Problems View**
```java
ProblemsView problemsView = new ProblemsView();
```

**Open Problems View**
```java
problemsView.open();
```

**Get All Errors/Warnigns**
```java
problemsView.getAllErrors();
problemsView.getAllWarnings();
```
