Work in progress... (almost done!)

Using minimal requirement simplify tests writing. It ensures that some action is done before a test execution, e.g. clean workspace or open Java EE perspective. Thus, you can omit doing this actions from @Before methods.
It's a powerful tool that provides cleaner code by using annotations.

# API/Abstract
* [Requirement](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.junit/src/org/jboss/reddeer/junit/requirement/Requirement.java)

# Implementation(s)
* [CleanWorkspaceRequirement](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.requirements/src/org/jboss/reddeer/requirements/cleanworkspace/CleanWorkspaceRequirement.java)
* [OpenPerspectiveRequirement](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.requirements/src/org/jboss/reddeer/requirements/openperspective/OpenPerspectiveRequirement.java)

# Usage
- OpenPerspectiveRequirement
Usage is simple. Annotate test class and define which perspective will be opened.
You can use one of the perspectives definitions from org.jboss.reddeer.eclipse plugin (package
[org.jboss.reddeer.eclipse.ui.perspectives](https://github.com/jboss-reddeer/reddeer/tree/master/plugins/org.jboss.reddeer.eclipse/src/org/jboss/reddeer/eclipse/ui/perspectives)):
CVSRepositoryExploringPerspective, DatabaseDebugPerspective, DatabaseDevelopmentPerspective, DebugPerspective, GitRepositoryExploringPerspective, JavaBrowsingPerspective, JavaEEPerspective, JavaPerspective, JavaScriptPerspective, JavaTypeHierarchyPerspective, JPAPerspective, PlanningPerspective, PluginDevelopmentPerspective, RemoteSystemExplorerPerspective, ResourcePerspective, TeamSynchronizingPerspective, WebPerspective

`
package test;

import org.jboss.reddeer.eclipse.ui.perspectives.JavaBrowsingPerspective;
import org.jboss.reddeer.junit.runner.RedDeerSuite;
import org.jboss.reddeer.requirements.openperspective.OpenPerspectiveRequirement.OpenPerspective;
import org.junit.Test;
import org.junit.runner.RunWith;

@RunWith(RedDeerSuite.class)
@OpenPerspective(JavaBrowsingPerspective.class)
public class Tests {
	
	@Test
	public void testCase() {
		//testCase logic
	}
}
`

See also [Requirements page](https://github.com/jboss-reddeer/reddeer/wiki/Requirements) and [Test configuration page](https://github.com/jboss-reddeer/reddeer/wiki/Tests-configuration)