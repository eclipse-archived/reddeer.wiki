## Test class annotation
```java
@JBossServer(state=ServerReqState.RUNNING, type=ServerReqType.AS7_1)
@RunWith(RedDeerSuite.class)
class MyServerTest {
     @InjectRequirement
     ServerRequirement requirement;

     @Test
     protected String testServerAdapter() {
          //e.g. you can get the name of the server as follows             
          requirement.getServerNameLabelText(requirement.getConfig());

          ... 
          //perform tests
     } 
}
```

## Set location of RedDeer configuration
```
-Dreddeer.config=/opt/rd-conf/
```

For more details you can follow more comprehensive [[ tutorial article | https://community.jboss.org/wiki/DatabaseSupportInJBossRedDeer ]]