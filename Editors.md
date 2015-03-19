## Api/Abstract
The main interface to interact with editors in RedDeer is `Editor` from `org.jboss.reddeer.workbench.api` plugin. Whenever you implement new editor, this is the interface to begin with.

## Implementation
* `DefaultEditor` is the most basic implementation of editors in RedDeer. This class should be used, whenever you need nothing more than basic operations (open, close, save, check whether is editor dirty, content assist, ...)
* `TextEditor` is extension of `DefaultEditor` and on top of it provides text operations for searching, selecting and altering text within this editor. This class should in general be used with eclipse editors implementing `ITextEditor`.
* `BrowserEditor`, from plugin `org.jboss.reddeer.eclipse` is extension of AbstractEditor and is used for instances of `org.eclipse.ui.internal.browser.WebBrowserEditor`. It provides standard browser operations as forward, reload, change url, ...

## Usage
```java
package test;
//skipped imports
@RunWith(RedDeerSuite.class)
@SuiteClasses(TestClass.class)
public class TestClass {

  @Test
  public void test(){
    //Currently active editor will gain focus
    new DefaultEditor(); 
    //some logic here
    //This will save&close currently active editor
    new DefaultEditor().close(true); 
  }

}
```
This is the most basic test scenario. This test focuses currently active editor (editor which is currently visible), execute some desired actions and save&close the editor - `close(boolean save)`.

## QuickFix
All editors extending AbstractEditor can use QuickFix assistant. QuickFix is always invokend using proper key combination. If none is found, QuickFix assistant will fail.

## Usage
```java
package test;
//skipped imports
@RunWith(RedDeerSuite.class)
@SuiteClasses(TestClass.class)
public class TestClass {

  @Test
  public void test(){
    TextEditor textEditor = new TextEditor();
    //lets say that our editor contains JavaClass text
    textEditor.selectText("JavaClass");
    ContentAssistant ca = textEditor.openQuickFixContentAssistant();
    ca.chooseProposal("Rename in file"));
    ....
  }

}
```

## CodeCompletion
All editors extending AbstractEditor can use code assistant. Code Assist is always invokend using proper key combination. If none is found, code assist will fail.

## Usage
```java
package test;
//skipped imports
@RunWith(RedDeerSuite.class)
@SuiteClasses(TestClass.class)
public class TestClass {

  @Test
  public void test(){
    TextEditor textEditor = new TextEditor();
    //open ContentAssistant
    ContentAssistant ca = textEditor.openContentAssistant();
    //choose some proposal
    ca.chooseProposal("enum");
  }

}
```

## OpenOn
All editors extending AbstractEditor can use OpenOn assistant. OpenOn is always invokend using proper key combination. If none is found, OpenOn assist will fail.

## Usage
```java
package test;
//skipped imports
@RunWith(RedDeerSuite.class)
@SuiteClasses(TestClass.class)
public class TestClass {

  @Test
  public void test(){
    //lets say that MyClass.java contains basic priltln hello world code
    TextEditor textEditor = new TextEditor(MyClass.java);
    //select println in editor
    textEditor.selectText("println"); 
    // open OpenOn assistant
    ContentAssistant ca = textEditor.openOpenOnAssistant();
    // choose some proposal
    ca.chooseProposal("Open Declaration");
    // for selected println, Open Declaration choice opens 
    // PrintStream.class class
    new TextEditor("PrintStream.class");
  }

}
```

## Validation markers
It's also possible to check validation markers. Also As-You-Type markers are supported.

## Usage
```java
package test;
//skipped imports
@RunWith(RedDeerSuite.class)
@SuiteClasses(TestClass.class)
public class TestClass {

  @Test
  public void test(){
    //lets say that MyClass.java contains basic priltln hello world code
    TextEditor textEditor = new TextEditor(MyClass.java);
    //Change System to Systemx - we will artificially create some validation
    //marker sice Systemx cannot be resolved
    textEditor.setText(textEditor.getText().replace("System", "Systemx"));
    textEditor.save();
    //wait for validation
    AbstractWait.sleep(TimePeriod.SHORT);
    assertEquals("Systemx cannot be resolved", 
       textEditor.getMarkers().get(0).getText());
  }

}
```