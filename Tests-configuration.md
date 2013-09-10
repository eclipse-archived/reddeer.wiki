There are few ways to configure tests:
* predefined requirement annotations
* user defined requirement annotations
* user defined requirement annotations with xml configuration

### Predefined requirement annotations
These requirements live in org.jboss.reddeer.requirements plugin and its usage is super-simple. Just annotate test class by desired annotation and RedDeer takes care of the rest.
```java
package test;

import org.jboss.reddeer.eclipse.ui.perspectives.JavaBrowsingPerspective;
import org.jboss.reddeer.junit.runner.RedDeerSuite;
import org.jboss.reddeer.requirements.cleanworkspace.CleanWorkspaceRequirement.CleanWorkspace;
import org.jboss.reddeer.requirements.openperspective.OpenPerspectiveRequirement.OpenPerspective;
import org.junit.Test;
import org.junit.runner.RunWith;

@RunWith(RedDeerSuite.class)
@CleanWorkspace
@OpenPerspective(JavaBrowsingPerspective.class)
public class Tests {

	@Test
	public void testCase1(){
		//testCase logic
	}
	
}
```
In this example, workspace will be cleaned (all projects from workspace will be deleted) and JavaBrowsingPerspective will be opened.
### User defined requirement annotations
####Definition of user defined annotations
Requirement annotation class must implement interface `Requirement<T>`, where `T` is the annotation itself. The interface has 3 methods, which are pretty obvious and we will show them on next example.
```java
package test;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;
import org.jboss.reddeer.junit.requirement.Requirement;
import test.TestRequirement.TestReq;

public class TestRequirement implements Requirement<TestReq> {

	@Retention(RetentionPolicy.RUNTIME)
	@Target(ElementType.TYPE)
	public @interface TestReq{
		
	}

	@Override
	public boolean canFulfill() {
		//test whether 
		return true;
	}

	@Override
	public void fulfill() {
		System.out.println("Fulfilling requirement");
	}

	@Override
	public void setDeclaration(TestReq declaration) {
		
	}

}
```
Notice annotation `TestReq` being declared as inner class of `TestRequirement`. This is because RedDeer needs to know what enclosing class should he use for each particular annotation. This annotation will be passed to its enclosing class via `setDeclaration` method. This is for that cases, where annotation has some fields as shown in next example.
```java
package test;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;
import org.jboss.reddeer.junit.requirement.Requirement;
import test.TestRequirementWithField.TestReqWithField;

public class TestRequirementWithField implements Requirement<TestReqWithField> {

	@Retention(RetentionPolicy.RUNTIME)
	@Target(ElementType.TYPE)
	public @interface TestReqWithField{
		String name();
	}

	private TestReqWithField testReqWithField;

	@Override
	public boolean canFulfill() {
		//test whether requirement can be fulfilled
		return true;
	}

	@Override
	public void fulfill() {
		System.out.println("Fulfilling requirement with parameter: "+testReqWithField.name());
	}

	@Override
	public void setDeclaration(TestReqWithField declaration) {
		this.testReqWithField = declaration;
	}
}
```

####Usage of user defined annotations
Usage is pretty straightforward:
```java
package test;

import org.jboss.reddeer.junit.runner.RedDeerSuite;
import org.junit.Test;
import org.junit.runner.RunWith;

import test.TestRequirement.TestReq;
import test.TestRequirementWithField.TestReqWithField;


@RunWith(RedDeerSuite.class)
@TestReq
@TestReqWithField(name="testParameter")
public class Tests {
	@Test
	public void testCase1(){
		System.out.println("Executing test");
	}	
}
```
This will ensure, that both requirements could be fulfilled (`canFulfill()` returns __true__) and consequently _will_ be fulfilled. When any of requirements couldn't be fulfilled (`canFulfill()` returned __false__), no requirement will be ateempted to fulfill and this test will be skipped.