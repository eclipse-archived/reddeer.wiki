# SWT Layer(draft, incubation)

SWT Layer provides API for SWT direct Widgets and Control manipulation currently based on [SWTBot](http://www.eclipse.org/swtbot/) and other API. 

### Usage
just add `org.jboss.reddeer.swt` into your MANIFEST.MF

## Basic client usage examples
### Control instances API
<pre>
<code>
// Object lookup
Shell shell = new WorkbenchShell();	
// Object state read
assertEquals("Eclipse",shell.getTitle());

// Object lookup
Button button = new PushButton("Ok");
// Object manipulation
button.click();
</code>
</pre>

## Exception handling
<pre>
<code>
WidgetNotAvailableException - widget was not found or it's unavailable, usually thrown by widget constructor
WidgetLostException() - widget was available but it's lost, usually thrown by widget method
DuplicateWidgetException() - multiple objects fulfils matching criteria 
</code>
</pre>
