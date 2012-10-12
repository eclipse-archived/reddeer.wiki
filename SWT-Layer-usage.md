# SWT Layer(draft, incubation)

The Red Deer SWT layer provides an API for directly accessing and manipulating SWT Widgets and Controls based on [SWTBot](http://www.eclipse.org/swtbot/). 

The SWT Layer is used by higher level RedDeer plugins. If you're testing Eclipse or RCP applications (for example,org.jboss.tools.eclipse), it's easier to use the higher level Red Deer API.

The SWT Layer can be used outside of Red Deer when direct SWT Widget manipulation is needed, making it it suitable for pure SWT application testing.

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

### Current Scope of Implementation

As of October 2012, these classes have been implemented in the SWT Layer [https://github.com/jboss-reddeer/reddeer/tree/master/org.jboss.reddeer.swt/src/org/jboss/reddeer/swt/api] (https://github.com/jboss-reddeer/reddeer/tree/master/org.jboss.reddeer.swt/src/org/jboss/reddeer/swt/api)

* Browser.java
* Button.java
* Canvas.java
* CLabel.java
* Combo.java
* Composite.java
* CoolBar.java
* CTabFolder.java
* DateTime.java
* ExpandBar.java
* Group.java
* Label.java
* Link.java
* List.java
* Menu.java
* ProgressBar.java
* Sash.java
* Scale.java
* ScrolledComposite.java
* Shell.java
* Slider.java
* Spinner.java
* StyledText.java
* TabFolder.java
* Table.java
* Text.java
* ToolBar.java
* Tray.java
* TreeItem.java
* Tree.java
