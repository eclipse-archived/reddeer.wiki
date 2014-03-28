## API / Abstract
* [WorkbenchPart](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.workbench/src/org/jboss/reddeer/workbench/WorkbenchPart.java) / [View](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.workbench/src/org/jboss/reddeer/workbench/view/View.java)
* implements [ReferencedComposite](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.swt/src/org/jboss/reddeer/swt/reference/ReferencedComposite.java)

## Implementation
* [ServersView](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.eclipse/src/org/jboss/reddeer/eclipse/wst/server/ui/view/ServersView.java)

## Tests Implementation
* [ServersViewTest](https://github.com/jboss-reddeer/reddeer/blob/master/tests/org.jboss.reddeer.eclipse.test/src/org/jboss/reddeer/eclipse/test/wst/server/ui/view/ServersViewTest.java)
* [ServerTest](https://github.com/jboss-reddeer/reddeer/blob/master/tests/org.jboss.reddeer.eclipse.test/src/org/jboss/reddeer/eclipse/test/wst/server/ui/view/ServerTest.java)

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
newServerPage.selectType("Basic","HTTP Server");
newServerPage.setName("TestHTTPServer");		
wizardDialog.finish();
```

**Get server by name**
```java
Server server = serversView.getServer("TestHTTPServer");
```

**Get all defined servers**
```java
List<Server> servers = serversView.getServers();
```

**Manage server**

To manage particular server [Server](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.eclipse/src/org/jboss/reddeer/eclipse/wst/server/ui/view/Server.java) class can be used
```java
Server server = serversView.getServer("TestHTTPServer");
server.restart();
```

**Get server status**

To get particulart server status [ServerLabel](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.eclipse/src/org/jboss/reddeer/eclipse/wst/server/ui/view/ServerLabel.java) class can be used
```java
ServerLabel serverLabel = serversView.getServer("TestHTTPServer").getLabel();
ServerState serverState = serverLabel.getState();
ServerPublishState serverPublishState = serverLabel.getPublishState();
```