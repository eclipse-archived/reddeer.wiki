Using minimal requirement simplify tests writing. It ensures that some action is done before a tests execution, e.g. clean workspace or open Java EE perspective. Thus, you can omit doing this actions from @BeforeClass methods.
It's a powerful tool that provides cleaner code by using annotations.

# API/Abstract
* [Requirement](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.junit/src/org/jboss/reddeer/junit/requirement/Requirement.java)

# Implementation(s)
* [CleanWorkspaceRequirement](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.requirements/src/org/jboss/reddeer/requirements/cleanworkspace/CleanWorkspaceRequirement.java)
* [OpenPerspectiveRequirement](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.requirements/src/org/jboss/reddeer/requirements/openperspective/OpenPerspectiveRequirement.java)

# Usage
- CleanWorkspaceRequirement

It has very simple usage - just annotate test class with @CleanWorkspace annotation.
 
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
This simple example demonstrates cleaning workspace before test cases are executed.

- OpenPerspectiveRequirement

Usage is simple. Annotate test class with @OpenPerspective annotation and define which perspective will be opened.
You can use one of the perspectives definitions from org.jboss.reddeer.eclipse plugin (package
[org.jboss.reddeer.eclipse.ui.perspectives](https://github.com/jboss-reddeer/reddeer/tree/master/plugins/org.jboss.reddeer.eclipse/src/org/jboss/reddeer/eclipse/ui/perspectives)).
 
		package tests;
		
		import org.jboss.reddeer.eclipse.ui.perspectives.JavaPerspective;
		import org.jboss.reddeer.junit.runner.RedDeerSuite;
		import org.jboss.reddeer.requirements.openperspective.OpenPerspectiveRequirement.OpenPerspective;
		import org.junit.Test;
		import org.junit.runner.RunWith;
		
		@RunWith(RedDeerSuite.class)
		@OpenPerspective(JavaPerspective.class)
		public class Tests {
			
			@Test
			public void testCase() {
				//testCase logic
			}
		}
In this example, we used JavaPerspective as value of OpenPerspective annotation, so JavaPerspective will be opened.

See also [Requirements page](https://github.com/jboss-reddeer/reddeer/wiki/Requirements) and [Test configuration page](https://github.com/jboss-reddeer/reddeer/wiki/Tests-configuration)