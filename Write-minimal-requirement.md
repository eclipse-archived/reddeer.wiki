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

# Writing requirement

To define your own requirement, you have to define class and annotation. Class is fulfilling requirement and annotation is representing our action. Creating requirement is described on simple example of creating requirement that will ensure that Console View is opened.

1. The first step is creating fulfilling java class.
```java
package requirements;

/**
 * This requirement ensures, that Console view is opened.
 */
public class OpenConsoleViewRequirement {

}
```
2. The second step is to create annotation that will represent our action.
```java
package requirements;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

/**
 * This requirement ensures, that Console view is opened.
 */
public class OpenConsoleViewRequirement {
	
	@Retention(RetentionPolicy.RUNTIME)
	@Target(ElementType.TYPE)
	public @interface OpenConsoleView{
		
	}
}
```
3. Each annotation requirement class must implement [Requirement<Annotation> interface](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.junit/src/org/jboss/reddeer/junit/requirement/Requirement.java). So the next step is to implement this interface. It consists of 3 methods. The generic parameter T will be our annotation created in previous step.
```java
package requirements;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

/*
 * Import out annotation in order to use it as generic argument of implemented interface Requirement<T>
 */
import org.jboss.reddeer.junit.requirement.Requirement;

import requirements.OpenConsoleViewRequirement.OpenConsoleView;

/**
 * This requirement ensures, that Console view is opened.
 */
public class OpenConsoleViewRequirement implements Requirement<OpenConsoleView>{
	
	@Retention(RetentionPolicy.RUNTIME)
	@Target(ElementType.TYPE)
	public @interface OpenConsoleView{
		
	}

	@Override
	public boolean canFulfill() {
		// TODO Auto-generated method stub
		return false;
	}

	@Override
	public void fulfill() {
		// TODO Auto-generated method stub
		
	}

	@Override
	public void setDeclaration(OpenConsoleView declaration) {
		// TODO Auto-generated method stub
		
	}
}
```
4. Now we finally implement desired action and the rest of required methods.

The method setDeclaration(T declaration) is used to set attributes in fulfilling class by values of elements specified in annotation when it is annotating class. In this requirement we don't have any elements in our annotation so we leave this method empty.
```java
package requirements;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

import org.jboss.reddeer.eclipse.ui.console.ConsoleView;
import org.jboss.reddeer.junit.requirement.Requirement;

import requirements.OpenConsoleViewRequirement.OpenConsoleView;

/**
 * This requirement ensures, that Console view is opened.
 */
public class OpenConsoleViewRequirement implements Requirement<OpenConsoleView>{
	
	private ConsoleView consoleView = new ConsoleView();
	
	@Retention(RetentionPolicy.RUNTIME)
	@Target(ElementType.TYPE)
	public @interface OpenConsoleView{
		
	}

	@Override
	public boolean canFulfill() {
		//console view can be always open
		return true;
	}

	@Override
	public void fulfill() {
		//do the action
		consoleView.open();
	}

	@Override
	public void setDeclaration(OpenConsoleView declaration) {
		//this annotation has no elements so we leave this method empty 
	}
}
```

Purpose of this example is just show how to create your own requirement. Requirements are useful when you are dealing with more complex actions like preparing database (e.g. creating tables and adding required records) or preparing server (e.g. adding and running server specified in user xml).

See also [Requirements page](https://github.com/jboss-reddeer/reddeer/wiki/Requirements) and [Test configuration page](https://github.com/jboss-reddeer/reddeer/wiki/Tests-configuration)
