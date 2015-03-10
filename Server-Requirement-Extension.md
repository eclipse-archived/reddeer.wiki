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

## Example of Database configuration file
```xml
<?xml version="1.0" encoding="UTF-8"?>
<testrun 
	xmlns="http://www.jboss.org/NS/Req" 
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xmlns:server="http://www.jboss.org/NS/ServerReq"
	xsi:schemaLocation="http://www.jboss.org/NS/Req http://www.jboss.org/schema/reddeer/RedDeerSchema.xsd 
						http://www.jboss.org/NS/ServerReq http://www.jboss.org/schema/reddeer/JBossServerRequirements.xsd">

	<requirements>
		<server:jboss-server-requirement name="JBoss-7.1">
			<server:type>
				<server:familyAS version="7.1"></server:familyAS>
			</server:type>
			<server:runtime>${jbosstools.test.jboss-as-7.1.home}</server:runtime>
		</server:jboss-server-requirement>
	</requirements>
</testrun>
```

## Set location of RedDeer configuration
```
-Dreddeer.config=/opt/rd-conf/
```

For more details you can follow more comprehensive [[ tutorial article | https://community.jboss.org/wiki/DatabaseSupportInJBossRedDeer ]]