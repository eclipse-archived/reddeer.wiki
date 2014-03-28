## API / Abstract
* [WorkbenchPart](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.workbench/src/org/jboss/reddeer/workbench/WorkbenchPart.java) / [View](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.workbench/src/org/jboss/reddeer/workbench/view/View.java) / [WorkbenchView](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.workbench/src/org/jboss/reddeer/workbench/view/impl/WorkbenchView.java) / [AbstractExplorer](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.eclipse/src/org/jboss/reddeer/eclipse/jdt/ui/AbstractExplorer.java) 
* implements [ReferencedComposite](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.swt/src/org/jboss/reddeer/swt/reference/ReferencedComposite.java)

## Implementation
* [ProjectExplorer](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.eclipse/src/org/jboss/reddeer/eclipse/jdt/ui/ProjectExplorer.java)

## Test Implementation
* [ProjectExplorerTest](https://github.com/jboss-reddeer/reddeer/blob/master/tests/org.jboss.reddeer.eclipse.test/src/org/jboss/reddeer/eclipse/test/jdt/internal/ui/ProjectExplorerTest.java)

## Usage
**Instantiate Project Explorer**
```java
ProjectExplorer projectExplorer = new ProjectExplorer();
```

**Open Project Explorer**
```java
projectExplorer.open();
```

**Select project within Project Explorer**
```java
projectExplorer.getProject("testProject").select();
```

**Get all projects contained in Project Explorer**
```java
projectExplorer.getProjects();
```

**Check if project is displayed within Project Explorer**
```java
boolean containsProject = projectExplorer.containsProject("testProject");
```