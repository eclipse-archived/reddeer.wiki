Since version 0.8, RedDeer is capable of running parameterized tests (similar to JUnit parameterized tests).

Usage is more or less same as usage of pure JUnit parameterized tests (as RedDeer builds on top of that) with few differences:
* There is no need to use `@RunWith(Parameterized.class)`. For tests class to be recognized as parameterized, the class has to contain method annotated `@Parameters`.
* If user want's to use requirements & other RedDeer specific functionality, he has to annotate that class with `@UseParametersRunnerFactory(ParameterizedRequirementsRunnerFactory.class)`.

Parameters could be passed using constructor, or injected into class using anontation `@Parameter` as it is in pure JUnit parameterized tests.
### Simple example
The simplest example would be
```java
package org.jboss.reddeer.snippet.runner.parameterized;

import java.util.Arrays;
import java.util.Collection;

import org.jboss.reddeer.junit.internal.runner.ParameterizedRequirementsRunnerFactory;
import org.jboss.reddeer.junit.runner.RedDeerSuite;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.junit.runners.Parameterized.Parameters;
import org.junit.runners.Parameterized.UseParametersRunnerFactory;

@RunWith(RedDeerSuite.class)
@UseParametersRunnerFactory(ParameterizedRequirementsRunnerFactory.class)
public class SimplestParameterizedTest {
	
	@Parameters
	public static Collection<Object> data(){
		return Arrays.asList(new Object[] {1,2,3,4,5});
	}
	
	private int fInput;
	
	public SimplestParameterizedTest(int input) {
		fInput = input;
	}
	
	@Test
	public void test(){
		System.out.println(fInput);
	}

}
```
[source code](https://github.com/jboss-reddeer/reddeer/blob/master/snippets/src/org/jboss/reddeer/snippet/runner/parameterized/SimplestParameterizedTest.java)

This would result into all test methods from class `SimplestParameterizedTest` to be run five times (once for each argument).
Exact result of such test will look like:
[[img/ParameterizedTestsResult1.png]]

### Advanced example with test suite and ServerRequirements
In this example we will have one top test suite class, which will contain two test classes (one is parameterized, one isn't).
We will see how parameterized tests can be named and how parameterized tests work together with requirements.
```java
package org.jboss.reddeer.snippet.runner.parameterized;

import org.jboss.reddeer.junit.runner.RedDeerSuite;
import org.junit.runner.RunWith;
import org.junit.runners.Suite.SuiteClasses;

@RunWith(RedDeerSuite.class)
@SuiteClasses({MyParameterizedTestClass.class, MySimpleTestClass.class})
public class MyTestSuite {

}
```
[source code](https://github.com/jboss-reddeer/reddeer/blob/master/snippets/src/org/jboss/reddeer/snippet/runner/parameterized/MyTestSuite.java)

```java
package org.jboss.reddeer.snippet.runner.parameterized;

import org.junit.Test;

public class MySimpleTestClass {

	@Test
	public void simpleTestClassTest1(){
		System.out.println("MySimpleTestClassTest1");
	}
	
	@Test
	public void simpleTestClassTest2(){
		System.out.println("ySimpleTestClassTest1");
	}
}
```
[source code](https://github.com/jboss-reddeer/reddeer/blob/master/snippets/src/org/jboss/reddeer/snippet/runner/parameterized/MySimpleTestClass.java)

```java
package org.jboss.reddeer.snippet.runner.parameterized;

import java.util.ArrayList;
import java.util.Collection;
import java.util.List;

import org.jboss.reddeer.junit.internal.runner.ParameterizedRequirementsRunnerFactory;
import org.jboss.reddeer.junit.requirement.inject.InjectRequirement;
import org.jboss.reddeer.requirements.server.ServerReqState;
import org.jboss.reddeer.requirements.server.apache.tomcat.ServerRequirement;
import org.jboss.reddeer.requirements.server.apache.tomcat.ServerRequirement.ApacheTomcatServer;
import org.junit.Test;
import org.junit.runners.Parameterized.Parameters;
import org.junit.runners.Parameterized.UseParametersRunnerFactory;

@UseParametersRunnerFactory(ParameterizedRequirementsRunnerFactory.class)
@ApacheTomcatServer(state = ServerReqState.RUNNING)
public class MyParameterizedTestClass {
	
	@InjectRequirement
	ServerRequirement req;

	@Parameters(name="{index}: {0}")
	public static Collection<String> data() {
		List<String> arrayList = new ArrayList<String>();
		arrayList.add("Test1");
		arrayList.add("Test2");
		arrayList.add("Test3");
		return arrayList;
	}
	private String argument;
	
	public MyParameterizedTestClass(String argument) {
		this.argument = argument;
	}

	@Test
	public void parameterizedTest1() {
		System.out.println("ParameterizedTest1 "+argument +" "+ req.getServerNameLabelText(req.getConfig()));
	}

	@Test
	public void parameterizedTest2() {
		System.out.println("ParameterizedTest2 "+argument+" "+ req.getServerNameLabelText(req.getConfig()));
	}

}
```
[source code](https://github.com/jboss-reddeer/reddeer/blob/master/snippets/src/org/jboss/reddeer/snippet/runner/parameterized/MyParameterizedTestClass.java)


And the result is:
[[img/ParameterizedTestsResult2.png]]

### More examples from RedDeer JUnit Test suite
* [parameterized test with parameter injected to constructor](https://github.com/jboss-reddeer/reddeer/blob/master/tests/org.jboss.reddeer.junit.test/src/org/jboss/reddeer/junit/test/execution/ParameterizedConstructorTest.java)
* [parameterized test with parameter injected to field](https://github.com/jboss-reddeer/reddeer/blob/master/tests/org.jboss.reddeer.junit.test/src/org/jboss/reddeer/junit/test/execution/ParameterizedFieldTest.java)
