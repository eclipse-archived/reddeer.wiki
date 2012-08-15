# SWT Layer(draft, incubation)

SWT Layer provides API for SWT direct Widgets and Control manipulation partially based on [SWTBot](http://www.eclipse.org/swtbot/). SWT Layer is used by higher level RedDeer plugins and it can be used as well outside RedDeer mainly when direct SWT Widgets manipulation is needed (mainly it's suitable for pure SWT application testing). If you're tetsing Eclipse or RCP application, it's better to use higher level RedDeer API usage (like org.jboss.tools.eclipse, etc).

### Usage
just add `org.jboss.reddeer.swt` into your MANIFEST.MF

## Basic client usage examples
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

// Select menuitem of the shell
Menu menu = new ShellMenu("Window","Properties");
menu.select();

</code>
</pre>

## Matchers
Menu instances provides constructors to allow use predefined or users custom matchers and multi-matchers builders (for regex lookup, etc.)
<pre>
<code>
RegexMatchers m = new RegexMatchers("Win.*", "Prefz.*");
Menu menu = new ShellMenu(m.getMatchers());
</code>
</pre>

## Exception handling
These are thrown by Reddeer SWT layer
<pre>
<code>
WidgetNotAvailableException - widget was not found or it's unavailable, usually thrown by widget constructor
WidgetLostException() - widget was available but it's lost, usually thrown by widget method
DuplicateWidgetException() - multiple objects fulfils matching criteria 
</code>
</pre>

If you want to react to these exception you need to catch them in your code:


<pre>
<code>
try {
  Button b = new PushButton("OK");
}
catch (WidgetNotAvailableException e) {
 doSomething();
}
</code>
</pre>
