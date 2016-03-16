###Step 1 - Create a new project of type "Red Deer Test"
To create a new Red Deer test project, navigate through shell menu File -> New -> Other and select RedDeer - RedDeer Test Plug-in

[[img/new_reddeer_project.png]]

Once an empty project is created by the wizard, you can define a package and create a test class. 


### Step 2 - Write your first test
Here's the code for a minimal functional test. This test verifies whether Eclipse configuration is empty or not.

```java
package org.jboss.reddeer.snippet.test;

import static org.junit.Assert.assertFalse;

import java.util.List;

import org.jboss.reddeer.common.logging.Logger;
import org.jboss.reddeer.swt.api.TreeItem;
import org.jboss.reddeer.swt.impl.button.PushButton;
import org.jboss.reddeer.swt.impl.menu.ShellMenu;
import org.jboss.reddeer.swt.impl.tree.DefaultTree;
import org.junit.Test;

public class SimpleTest {

	private Logger logger = new Logger(SimpleTest.class);
	
    @Test
    public void TestIt() {

        new ShellMenu("Help", "About Eclipse Platform").select();
        new PushButton("Installation Details").click();

        DefaultTree ConfigTree = new DefaultTree();
        List<TreeItem> ConfigItems = ConfigTree.getAllItems();

        assertFalse ("The list is empty!", ConfigItems.isEmpty());
        for (TreeItem item : ConfigItems) {
            logger.info("Found: " + item.getText());
        }
    }
}
```
[source code](https://github.com/jboss-reddeer/reddeer/blob/master/snippets/src/org/jboss/reddeer/snippet/test/SimpleTest.java)

After you save your source file, you can run this test.


### Step 3 - Test execution
To run a test, open context menu Run As -> Red Deer Test on a project:

[[img/run_reddeer_test.png]]

And that's all - there is green bar!

[[img/reddeer_test_output.png]]

Congratulations! You've created and run your first Red Deer test!
