# SWT Layer(draft, incubation)

SWT Layer provides API for direct Widgets and Control manipulation currently based on [SWTBot](http://www.eclipse.org/swtbot/) and other API. 

### Usage
just add `org.jboss.reddeer.swt` into your MANIFEST.MF

### Pros
+ no [SWTBot](http://www.eclipse.org/swtbot/) dependencies for clients
+ error handling control (TBD)
+ improved logging and debugging (TBD)
+ safe operation (no need to solve focus, activity etc.)
+ separation lookup from actions
+ more "standard" API way (interfaces, abstract, implementations)
+ bot compatible method naming convention (if suitable)
+ fast learning curve

### Cons
- sometimes code can be little bit longer than when SWTBot is used
- it's an additional layer

## Usage examples
### Control instances API
<pre>
<code>
Shell shell = new WorkbenchShell();	// this only locates shell, Widget not found is thrown when not found
Shell shell = new DefaultShell();	
Button button = new ActiveButton();
Button button = new PushButton("");
</code>
</pre>
### Lookup API (still under consideration)
<pre>
<code>
Shell shell = Lookup.shell.byName("New Seam Project");
Shell shell = Lookup.shell.byRegex("New Seam Project");
Shell[] shell = Lookup.shells.byName("New Seam Project");
</code>
</pre>
## Exception handling  (still under consideration)
<pre>
<code>
WidgetLostException() - widget was available but it's lost 
WidgetNotAvailableException - widget was not found or it's unavailable
WidgetNullException() - widget is Null means // this exception is still under consideration
</code>
</pre>
