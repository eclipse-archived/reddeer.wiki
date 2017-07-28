[RedDeerSuite](https://github.com/eclipse/reddeer/blob/master/plugins/org.eclipse.reddeer.junit/src/org/eclipse/reddeer/junit/runner/RedDeerSuite.java) takes care of proper test initialization and configuration. Every RedDeer test class 
should be run with RedDeerSuite.

```java
@RunWith(RedDeerSuite.class)
public class Tests {

    @Test
    public void testCaseOne(){
        // test something
    }

    @Test
    public void testCaseTwo(){
        // test something
    }
}
```

You can also annotate your test suite

```java
@RunWith(RedDeerSuite.class)
@SuiteClasses({
    Test1.class,
    Test2.class
})
public class TestsSuite {

}
```