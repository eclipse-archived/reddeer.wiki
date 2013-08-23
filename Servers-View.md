## API / Abstract
* [WorkbenchPart](https://github.com/jboss-reddeer/reddeer/blob/master/org.jboss.reddeer.workbench/src/org/jboss/reddeer/workbench/WorkbenchPart.java) / [View](https://github.com/jboss-reddeer/reddeer/blob/master/org.jboss.reddeer.workbench/src/org/jboss/reddeer/workbench/view/View.java)
* implements [ReferencedComposite](https://github.com/jboss-reddeer/reddeer/blob/master/org.jboss.reddeer.swt/src/org/jboss/reddeer/swt/reference/ReferencedComposite.java)

## Implementation
* [ServersView](https://github.com/jboss-reddeer/reddeer/blob/master/org.jboss.reddeer.eclipse/src/org/jboss/reddeer/eclipse/wst/server/ui/view/ServersView.java)

## Tests Implementation
* [ServersViewTest](https://github.com/jboss-reddeer/reddeer/blob/master/org.jboss.reddeer.eclipse.test/src/org/jboss/reddeer/eclipse/test/wst/server/ui/view/ServersViewTest.java)
* [ServerTest](https://github.com/jboss-reddeer/reddeer/blob/master/org.jboss.reddeer.eclipse.test/src/org/jboss/reddeer/eclipse/test/wst/server/ui/view/ServerTest.java)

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