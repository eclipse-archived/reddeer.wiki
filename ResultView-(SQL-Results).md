## API / Abstract
* [WorkbenchPart](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.workbench/src/org/jboss/reddeer/workbench/WorkbenchPart.java) / [View](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.workbench/src/org/jboss/reddeer/workbench/view/View.java) / [WorkbenchView](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.workbench/src/org/jboss/reddeer/workbench/view/impl/WorkbenchView.java)
* implements [ReferencedComposite](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.swt/src/org/jboss/reddeer/swt/reference/ReferencedComposite.java)

## Implementation
* [LogView](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.eclipse/src/org/jboss/reddeer/eclipse/ui/views/log/LogView.java)

## Tests Implementation
* [LogViewTest](https://github.com/jboss-reddeer/reddeer/blob/master/tests/org.jboss.reddeer.eclipse.test/src/org/jboss/reddeer/eclipse/test/ui/views/log/LogViewTest.java)

## Usage
**Instantiate Error Log View**

```java
LogView logView = new LogView();
```

**Open Error Log View**

```java
logView.open();
```

**Get Messages**

```java
List<LogMessage> messages = logView.getErrorMessages();
List<LogMessage> messages = logView.getInfoMessages();
List<LogMessage> messages = logView.getOKMessages();
List<LogMessage> messages = logView.getWarningMessages();
```

**Get message info**

To gather information about particular message within Error Log View [LogMessage](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.eclipse/src/org/jboss/reddeer/eclipse/ui/views/log/LogMessage.java) class can be used

```java
LogMessage logMessage = logView.getErrorMessages().get(0);
int severity = logMessage.getSeverity();
String message = logMessage.getMessage();
String pluginName = logMessage.getPlugin();
String date = logMessage.getDate();
String stackTrace = logMessage.getStackTrace();
String sessionData = logMessage.getSessionData();
```
