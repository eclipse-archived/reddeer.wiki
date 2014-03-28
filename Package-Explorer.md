## API / Abstract
* [WorkbenchPart](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.workbench/src/org/jboss/reddeer/workbench/WorkbenchPart.java) / [View](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.workbench/src/org/jboss/reddeer/workbench/view/View.java) / [WorkbenchView](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.workbench/src/org/jboss/reddeer/workbench/view/impl/WorkbenchView.java) / [AbstractExplorer](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.eclipse/src/org/jboss/reddeer/eclipse/jdt/ui/AbstractExplorer.java) 
* implements [ReferencedComposite](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.swt/src/org/jboss/reddeer/swt/reference/ReferencedComposite.java)

## Implementation
* [PackageExplorer](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.eclipse/src/org/jboss/reddeer/eclipse/jdt/ui/packageexplorer/PackageExplorer.java)

## Test Implementation
* [PackageExplorerTest](https://github.com/jboss-reddeer/reddeer/blob/master/tests/org.jboss.reddeer.eclipse.test/src/org/jboss/reddeer/eclipse/test/jdt/ui/packageexplorer/PackageExplorerTest.java)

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
packageExplorer.getProject("testProject").select();
```

**Get all projects contained in Package Explorer**
```java
packageExplorer.getProjects();
```

**Check if project is displayed within Package Explorer**
```java
boolean containsProject = packageExplorer.containsProject("testProject");
```