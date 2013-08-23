## API / Abstract
* [WorkbenchPart](https://github.com/jboss-reddeer/reddeer/blob/master/org.jboss.reddeer.workbench/src/org/jboss/reddeer/workbench/WorkbenchPart.java) / [View](https://github.com/jboss-reddeer/reddeer/blob/master/org.jboss.reddeer.workbench/src/org/jboss/reddeer/workbench/view/View.java)
* implements [ReferencedComposite](https://github.com/jboss-reddeer/reddeer/blob/master/org.jboss.reddeer.swt/src/org/jboss/reddeer/swt/reference/ReferencedComposite.java)

## Implementation
* [ServersView](https://github.com/jboss-reddeer/reddeer/blob/master/org.jboss.reddeer.eclipse/src/org/jboss/reddeer/eclipse/wst/server/ui/view/ServersView.java)

## Tests Implementation
* [ServersViewTest](https://github.com/jboss-reddeer/reddeer/blob/master/org.jboss.reddeer.eclipse.test/src/org/jboss/reddeer/eclipse/test/wst/server/ui/view/ServersViewTest.java)
* [ServerTest](https://github.com/jboss-reddeer/reddeer/blob/master/org.jboss.reddeer.eclipse.test/src/org/jboss/reddeer/eclipse/test/wst/server/ui/view/ServerTest.java)

## Usage
**Instantiate Servers View**
```java
ServersView serversView = new ServersView();
```

**Open Servers View**
```java
serversView.open();
```

**Add server**
```java
NewServerWizardDialog wizardDialog = serversView.newServer();
NewServerWizardPage newServerPage = wizardDialog.getFirstPage();
newServerPage.selectType(<pathToServerTypeWithinServerTypeTree>);
newServerPage.setName(<newServerName>);		
wizardDialog.finish();
```

**Get server by name**
```java
Server = serversView.getServer(<serverName>);
```

**Get all defined servers**
```java
List<Server> servers = serversView.getServers();
```