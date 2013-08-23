## API / Abstract
* [WorkbenchPart](https://github.com/jboss-reddeer/reddeer/blob/master/org.jboss.reddeer.workbench/src/org/jboss/reddeer/workbench/WorkbenchPart.java) / [View](https://github.com/jboss-reddeer/reddeer/blob/master/org.jboss.reddeer.workbench/src/org/jboss/reddeer/workbench/view/View.java) / [WorkbenchView](https://github.com/jboss-reddeer/reddeer/blob/master/org.jboss.reddeer.workbench/src/org/jboss/reddeer/workbench/view/impl/WorkbenchView.java) 
* implements [ReferencedComposite](https://github.com/jboss-reddeer/reddeer/blob/master/org.jboss.reddeer.swt/src/org/jboss/reddeer/swt/reference/ReferencedComposite.java)

## Implementation
* [OutlineView](https://github.com/jboss-reddeer/reddeer/blob/master/org.jboss.reddeer.eclipse/src/org/jboss/reddeer/eclipse/ui/views/contentoutline/OutlineView.java)

## Test Implementation
* [OutlineViewTest](https://github.com/jboss-reddeer/reddeer/blob/master/org.jboss.reddeer.eclipse.test/src/org/jboss/reddeer/eclipse/test/ui/views/contentoutline/OutlineViewTest.java)

## Usage
**Instantiate Package Explorer**
```java
PackageExplorer packageExplorer = new PackageExplorer();
```

**Open Package Explorer**
```java
packageExplorer.open();
```

**Select project within Package Explorer**
```java
packageExplorer.selectProject("testProject");
```

**Get all projects contained in Package Explorer**
```java
packageExplorer.getProjects();
```

**Check if project is displayed within Package Explorer**
```java
boolean containsProject = packageExplorer.containsProject("testProject");
```