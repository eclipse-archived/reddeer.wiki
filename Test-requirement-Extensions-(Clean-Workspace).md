

# API/Abstract
* [Requirement](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.junit/src/org/jboss/reddeer/junit/requirement/Requirement.java)

# Implementation(s)
* [CleanWorkspaceRequirement](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.requirements/src/org/jboss/reddeer/requirements/cleanworkspace/CleanWorkspaceRequirement.java)
* [OpenPerspectiveRequirement](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.requirements/src/org/jboss/reddeer/requirements/openperspective/OpenPerspectiveRequirement.java)

# Usage
- CleanWorkspaceRequirement

It has very simple usage - just annotate test class with @CleanWorkspace annotation.
```java
package reddeertest;
		
import org.jboss.reddeer.junit.runner.RedDeerSuite;
import org.jboss.reddeer.requirements.cleanworkspace.CleanWorkspaceRequirement.CleanWorkspace;
import org.junit.Test;
import org.junit.runner.RunWith;
		
@RunWith(RedDeerSuite.class)
@CleanWorkspace
public class Tests {
			
	@Test
	public void testCase() {
		//testCase logic
	}
}
```
This simple example demonstrates cleaning workspace before test cases are executed.

See also [Writing minimal requirement](https://github.com/jboss-reddeer/reddeer/wiki/Write-minimal-requirement), [Requirements page](https://github.com/jboss-reddeer/reddeer/wiki/Requirements) and [Test configuration page](https://github.com/jboss-reddeer/reddeer/wiki/Tests-configuration)