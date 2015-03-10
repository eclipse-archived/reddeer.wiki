## Test class annotation
```java
@JBossServer(state=ServerReqState.RUNNING, type=ServerReqType.AS7_1)
@RunWith(RedDeerSuite.class)
class MyServerTest {
     @InjectRequirement
     ServerRequirement dbRequirement;

     @Test
     public void testServerDeploy {
         //todo
     }
}
```

## Set location of RedDeer configuration
```
-Dreddeer.config=/opt/rd-conf/
```

For more details you can follow more comprehensive [[ tutorial article | https://community.jboss.org/wiki/DatabaseSupportInJBossRedDeer ]]