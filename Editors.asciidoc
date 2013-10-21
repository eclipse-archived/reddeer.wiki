## Api/Abstract
The main interface to interact with editors in RedDeer is `Editor` from `org.jboss.reddeer.workbench.editor` plugin. Whenever you implement new editor, this is the interface to begin with.

## Implementation
* `DefaultEditor` is the most basic implementation of editors in RedDeer is `DefaultEditor`. This class should be used, whenever you need nothing more than basic operations (open, close, save, check whether is editor dirty, ...)
* `TextEditor` is extension of `DefaultEditor` and on top of it provides basic text operations (for version 0.4 there are just few methods to operate with text, but this will improve with RedDeer 0.5). This class should in general be used with eclipse editors implementing `ITextEditor`.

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
Sorry. Editor capability for quickFix is not yet implemented. As a workaround you can invoke QuickFix shell from Problems View and then use `org.jboss.reddeer.eclipse.ui.ide.QuickFixDialog`.

## CodeCompletion
This feature will be introduced in RedDeer 0.5 