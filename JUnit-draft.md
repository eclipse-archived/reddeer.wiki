#DRAFT!
## JUnit Component
JUnit component takes care of running tests and provide tools for initial configuration of tests (via annotations and configuration xml files)
### Basic testsuite
For simple use of RedDeer JUnit component, just annotate your test class as `@RedDeerTestSuite` like so:
```java
package org.jboss.reddeer.test;

import org.jboss.reddeer.junit.runner.RedDeerSuite;
import org.junit.Test;
import org.junit.runner.RunWith;


@RunWith(RedDeerSuite.class)
public class Tests {

	@Test
	public void testCaseOne(){
		// logic
	}
	
	@Test
	public void testCaseTwo(){
		// logic
	}

}
```
Konfigurace
Vlastni konfigurace
Anotace
Injection