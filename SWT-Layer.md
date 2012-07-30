# SWT Layer

SWT Layer provides API for direct Widgets and Control manipulation based on SWTBot and other API. 

### Pros
+ clean & simple
+ no SWTBot dependencies for clients
+ error handling control (TBD)
+ improved logging and debugging (TBD)
+ safe operation (no need to solve focus, activity etc.)
+ separation lookup from actions
+ standard API way (interfaces, abstract, implementations)
+ bot compatible method naming convention
+ fast learning curve

### Cons
- sometimes code can be little bit longer than when SWTBot is used
- it's an additional layer

## Usage examples
### Control instances API
Shell shell = new WorkbenchShell();	// this only locates shell, Widget not found is thrown when not found
Shell shell = new DefaultShell();	
Button button = new ActiveButton();
Button button = new PushButton("");

### Lookup API (still under consideration)
Shell shell = Lookup.shell.byName("New Seam Project");
Shell shell = Lookup.shell.byRegex("New Seam Project");
Shell[] shell = Lookup.shells.byName("New Seam Project");

## Exception handling  (still under consideration)
WidgetLostException() - widget was available but it's lost 
WidgetNotAvailableException - widget was not found or it's unavailable
WidgetNullException() - widget is Null means // this exception is still under consideration
