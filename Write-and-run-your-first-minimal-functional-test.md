This section describes how to create and run your first Red Deer test.

### Step 1 - Install Eclipse
For this illustration, we'll use Kepler

###Step 2 - Install Red Deer into Eclipse
In Eclipse, navigate to: Help->Install New Software:

Then, enter the Red Deer update site URL. For this illustration, we'll use the latest stable version (0.4.0):
```
http://download.jboss.org/jbosstools/updates/stable/kepler/core/reddeer/0.4.0/
```
[[img/install_reddeer.png]]

See also [Installation page](https://github.com/jboss-reddeer/reddeer/wiki/Installation) for more details on installing Red Deer

###Step 3 - Create a new Project of Type "Red Deer Test"

[[img/new_reddeer_project.png]]

Step 4 - Add the Test Source Code

```
package com.example.redhat.qe;

import static org.junit.Assert.assertFalse;
import java.util.List;
import org.jboss.reddeer.swt.api.TreeItem;
import org.jboss.reddeer.swt.impl.button.PushButton;
import org.jboss.reddeer.swt.impl.menu.ShellMenu;
import org.jboss.reddeer.swt.impl.tree.DefaultTree;
import org.junit.Test;

public class SimpleTest {

	@Test
	public void TestIt() {
		
		new ShellMenu("Help", "About Eclipse Platform").select();
		new PushButton("Installation Details").click();

		DefaultTree RepoTree = new DefaultTree();
		List<TreeItem> repoItems = RepoTree.getAllItems();
		
		assertFalse ("The list is empty!", repoItems.isEmpty());
		for (TreeItem item : repoItems) {
			System.out.println ("Found: " + item.getText());
		}
	}
}
```

Step 5 - Run the Test

[[img/run_reddeer_test.png]]

And - there's the green bar!

[[img/reddeer_test_output.png]]




