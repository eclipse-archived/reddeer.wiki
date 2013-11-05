Work in progress...

Requirements are easy to use and also easy to write. This article is a tutorial in which you learn how to write your own requirements.

It is assumed that you have [basic informations about requirements](https://github.com/jboss-reddeer/reddeer/wiki/Write-minimal-requirement). See also [more informations about requirements](https://github.com/jboss-reddeer/reddeer/wiki/Requirements)

## Creating requirement

Let's create simple requirement that will assure that Console View is opened.

1. The first step is pretty obvious - create java class.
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
4. Finally, we implement desired action and remaining methods.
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


See also [Requirements page](https://github.com/jboss-reddeer/reddeer/wiki/Requirements) and [Test configuration page](https://github.com/jboss-reddeer/reddeer/wiki/Tests-configuration)