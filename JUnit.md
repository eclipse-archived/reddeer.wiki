# JUnit Component
This component is an extension of JUnit framework that contains features useful during UI testing. It is not specific to any UI testing framework, although it is packaged as OSGI bundle.

It supports:

 * preparing prerequisites required by the tests
 * convenient configuration of such prerequisites (XML file)
 * running the same test with different configuration files in one test run

## Requirements
Requirement represents one prerequisite of a test (e.g. created user or running server). It consists of two parts:

 * requirement declaration (in a form of annotation)
 * code for fulfilling the requirement (java class)

If the requirement cannot be fulfilled the test is not executed.That is the biggest difference from the @BeforeClass annotation from JUnit framework.

### Simple Requirement
consists just from an annotation without any parameters and from the fulfilling class.

#### Example
You have a test that requires admin user to be present in the database. You do not care if it is already there or not. If not, you want it to be created before the test methods are executed.

#### Requirement usage
This is how you declare the requirement that admin user has to be present in the database:

<pre>
<code>
@RunWith(RedDeerSuite.class)
@AdminUser
public class AdminUserTest {
        @Test
        public void test(){

        }
}
</code>
</pre>

#### Requirement 
This is how you create a class for fulfilling the declared requirement (the annotation needs to be an inner member of the class implementing Requirement interface)

<pre>
<code>
public class AdminUserRequirement implements Requirement<AdminUser> {

        @Retention(RetentionPolicy.RUNTIME)
        @Target(ElementType.TYPE)
        public @interface AdminUser {
        }

        public boolean canFulfill() {
                // return true if you can connect to the database
                return true;
        }

        public void fulfill() {
                // create an admin user in the database if it does not exist yet
        }

        @Override
        public void setDeclaration(AdminUser declaration) {
                // no need to access the annotation
        }
}
</code>
</pre>

### Requirement with parameters
consists of an annotation with several parameters and from the fulfilling class that can access those parameters.

#### Example
If you do not want a special requirement for each user you can create an annotation with user name parameter. The requirement fulfilling code will have access to that parameter and will create an appropriate user in the database if needed.

#### Requirement usage
This is how you declare the requirement that user with name ''admin'' has to be present in the database:
<pre>
<code>
@RunWith(RedDeerSuite.class)
@User(name="admin")
public class UserTest {
        @Test
        public void test(){

        }
}
</code>
</pre>
#### Requirement
This is how you access the parameters of the declared annotation.
<pre>
<code>
public class UserRequirement implements Requirement<User> {

        @Retention(RetentionPolicy.RUNTIME)
        @Target(ElementType.TYPE)
        public @interface User {
                String name();
        }

        private User user;

        public boolean canFulfill() {
                // return true if you can connect to the database
                return true;
        }

        public void fulfill() {
                user.name();
                // create a user with name admin in the database if it does not exist yet
        }

        @Override
        public void setDeclaration(User user) {
                this.user = user;
        }
}
</code>
</pre>
### Requirements Configuration
Red Deer JUnit component provides support for easy test run configuration by providing its own XML schema. To create a test run configuration you need to create the XML file and point Red Deer either to that file or to the folder containing several XML configuration files by specifying the following property on the command line:
<pre>
<code>
-Dreddeer.config=/home/path/to/file/or/directory
</code>
</pre>
You can make use of this configuration file to configure your own requirements in two ways:

 * Use simple property based (key-value) configuration. You need to provide setter methods in you requirement class for each configuration property.
 * Create your own XML schema that can be hooked into the XML configuratio file. You need to create a special configuration object that will be injected into your requirement.

### Requirement with property based configuration
Makes use of simple, property based, configuration in Red Deer configuration file. Mandatory XSD schema will is available on public site. Until than you need to have it locally available in the configuration validation phase (you can download it here: https://github.com/jboss-reddeer/reddeer/blob/master/org.jboss.reddeer.junit/resources/RedDeerRequirements.xsd).

#### Example
You probably do not want to hard-code some database information into your java code. You can put that configuration into Red Deer's configuration file.

#### Configuration file
<pre>
    &lt;?xml version="1.0" encoding="UTF-8"?>
    &lt;testrun
        xmlns="http://www.jboss.org/NS/Req"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:schemaLocation="http://www.jboss.org/NS/Req RedDeerSchema.xsd">

        &lt;requirements>
                &lt;requirement class="org.jboss.reddeer.wiki.user.db.simple.UserRequirement" name="userRequirement">
                        &lt;property key="name" value="USERS_ADMINISTRATION" />
                        &lt;property key="ip" value="127.0.0.1" />
                &lt;/requirement>
        &lt;/requirements>
    &lt;/testrun>
</pre>
#### Requirement usage
This is how you declare the requirement that user with name ''admin'' has to be present in the database:
<pre>
<code>
@RunWith(RedDeerSuite.class)
@User(name="admin")
public class UserTest {
        @Test
        public void test(){

        }
}
</code>
</pre>
#### Requirement
Since it is possible to use requirements without any configuration, you need to let Red Deer know that you'd like to use property based config by implementing marking PropertyConfiguration interface.
<pre>
<code>
public class UserRequirement implements Requirement<User>, PropertyConfiguration {

        @Retention(RetentionPolicy.RUNTIME)
        @Target(ElementType.TYPE)
        public @interface User {
                String name();
        }

        private User user;

        private String name;

        private String ip;

        public boolean canFulfill() {
                // return true if you can connect to the database with the specified name and ip
                return true;
        }

        public void fulfill() {
                user.name();
                // create an admin user in the database if it does not exist yet
        }

        @Override
        public void setDeclaration(User user) {
                this.user = user;
        }

        public void setName(String name) {
                this.name = name;
        }

        public void setIp(String ip) {
                this.ip = ip;
        }
}
</code>
</pre>
### Requirement with custom schema
Makes use of Red Deer configuration file but provides its own XML schema. This is more complex than property based configuration but prevents you from typoes, allows you to refactor your code without a need for changes in configuration files and you can mark some properties as required so that XML schema validation will prevents you from forgetting some parameters. It is intended mainly if you provide your requirements for other teams or components.

#### Example
You've got many configuration options or you are gonna to use the user requirements in several configuration files. You can create a simple XSD schema and read it using JAXB annotations and all withing Red Deer configuration file.

#### Configuration file
<pre>
<code>
&lt;?xml version="1.0" encoding="UTF-8"?>
&lt;testrun
        xmlns="http://www.jboss.org/NS/Req"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xmlns:user="http://www.jboss.org/NS/user-schema"
        xsi:schemaLocation="http://www.jboss.org/NS/Req RedDeerSchema.xsd http://www.jboss.org/NS/user-schema user-schema.xsd">

        &lt;requirements>
                &lt;user:user-requirement name="user-requirement">
                        &lt;user:db-name>USERS_ADMINISTRATION</user:db-name>
                        &lt;user:ip>127.0.0.1</user:ip>
                        &lt;user:port>1111</user:port>
                &lt;/user:user-requirement>
        &lt;/requirements>
&lt;/testrun>
</code>
</pre>
#### XSD schema (user-schema.xsd)
<pre>
<code>
&lt;?xml version="1.0" encoding="UTF-8"?>
&lt;xs:schema
        xmlns:xs="http://www.w3.org/2001/XMLSchema"
        elementFormDefault="qualified"
        targetNamespace="http://www.jboss.org/NS/user-schema"
        xmlns:user="http://www.jboss.org/NS/user-schema"
        xmlns:rd="http://www.jboss.org/NS/Req">

        &lt;!-- Import basic RedDeer requirements -->
        &lt;xs:import namespace="http://www.jboss.org/NS/Req" schemaLocation="RedDeerSchema.xsd" />

        &lt;!-- Specify user-requirement -->
        &lt;xs:element name="user-requirement" type="user:userRequirementType" substitutionGroup="rd:abstractRequirement">
                &lt;xs:annotation>
                        &lt;xs:documentation>Specifies all data needed to create a user in the database</xs:documentation>
                </xs:annotation>
        </xs:element>

        &lt;!-- type for user-requirement -->
        &lt;xs:complexType name="userRequirementType">
                &lt;xs:complexContent>
                        &lt;xs:extension base="rd:abstractRequirementType">
                                &lt;xs:sequence>
                                        &lt;xs:element name="db-name" type="xs:string" minOccurs="1" maxOccurs="1"/>
                                        &lt;xs:element name="ip" type="xs:string" minOccurs="1" maxOccurs="1"/>
                                        &lt;xs:element name="port" type="xs:string" minOccurs="1" maxOccurs="1"/>
                                &lt;/xs:sequence>
                        &lt;/xs:extension>
                &lt;/xs:complexContent>
        &lt;/xs:complexType>
&lt;/xs:schema>
</code>
</pre>
#### Requirement usage
This is how you declare the requirement that user with name ''admin'' has to be present in the database:
<pre>
<code>
@RunWith(RedDeerSuite.class)
@User(name="admin")
public class UserTest {
        @Test
        public void test(){

        }
}
</code>
</pre>
#### Requirement configuration
To read the configuration from Red Deer's configuration file using your own schema you need to create a configuration object with JAXB annotaions.
<pre>
<code>
@XmlRootElement(name="user-requirement", namespace="http://www.jboss.org/NS/user-schema")
public class UserConfiguration {

        private String dbName;

        private String ip;

        private String port;

        public String getIp() {
                return ip;
        }

        @XmlElement(namespace="http://www.jboss.org/NS/user-schema")
        public void setIp(String ip) {
                this.ip = ip;
        }

        public String getPort() {
                return port;
        }

        @XmlElement(namespace="http://www.jboss.org/NS/user-schema")
        public void setPort(String port) {
                this.port = port;
        }

        public String getDbName() {
                return dbName;
        }

        @XmlElement(name="db-name", namespace="http://www.jboss.org/NS/user-schema")
        public void setDbName(String dbName) {
                this.dbName = dbName;
        }
</code>
</pre>
#### Requirement
Since it is possible to use requirements without any configuration or with property based configuration, you need to let Red Deer know that you'd like to use custom configuration by implementing CustomConfiguration. You'll also need to say the class of JAXB annotated object (called configuration).
<pre>
<code>
public class UserRequirement implements Requirement<User>, CustomConfiguration<UserConfiguration> {

        @Retention(RetentionPolicy.RUNTIME)
        @Target(ElementType.TYPE)
        public @interface User {
                String name();
        }

        private User user;

        private UserConfiguration userConfiguration;

        public boolean canFulfill() {
                // return true if you can connect to the database
                return true;
        }

        public void fulfill() {
                user.name();
                userConfiguration.getDbName();
                userConfiguration.getPort();
                userConfiguration.getIp();
                // create an admin user in the database if it does not exist yet
        }

        @Override
        public void setDeclaration(User user) {
                this.user = user;
        }

        @Override
        public Class<UserConfiguration> getConfigurationClass() {
                return UserConfiguration.class;
        }

        @Override
        public void setConfiguration(UserConfiguration config) {
                this.userConfiguration = config;
        }
}
</code>
</pre>
### Accessing XML configuration from within test class
It is possible to inject the whole Requirement instance into the test class so that you are able to access the configuration defined in the XML file. 

#### Example
You need to access user's password (defined in the XML configuration file) in your test.  You can inject the whole UserRequirement instance into the test's property and access all data that the requirement exposes.  

#### Configuration file
<pre>
    &lt;?xml version="1.0" encoding="UTF-8"?>
    &lt;testrun
        xmlns="http://www.jboss.org/NS/Req"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:schemaLocation="http://www.jboss.org/NS/Req RedDeerSchema.xsd">

        &lt;requirements>
                &lt;requirement class="org.jboss.reddeer.wiki.user.db.password.UserRequirement" name="userRequirement">
			&lt;property key="name" value="USERS_ADMINISTRATION" />
			&lt;property key="ip" value="127.0.0.1" />
			&lt;property key="password" value="abc123" />
		&lt;/requirement>
        &lt;/requirements>
    &lt;/testrun>
</pre>
#### Requirement usage
This is how you inject the UserRequirement instance into the test and access the password.
<pre>
<code>
@RunWith(RedDeerSuite.class)
@User(name="admin")
public class UserTest {
	
	@InjectRequirement
	private UserRequirement userRequirement;
	
	@Test
	public void test(){
		System.out.println(userRequirement.getPassword());
	}
}
</code>
</pre>
#### Requirement
The UserRequirement need to provide methods for accessing data (in this case getPassword()). 
<pre>
<code>
public class UserRequirement implements Requirement<User>, PropertyConfiguration{

	@Retention(RetentionPolicy.RUNTIME)
	@Target(ElementType.TYPE)
	public @interface User {
		String name();
	}
	
	private User user;
	
	private String name;
	
	private String ip;
	
	private String password;
	
	public boolean canFulfill() {
		// return true if you can connect to the database
		return true;
	}

	public void fulfill() {
		user.name();
		// create an admin user in the database if it does not exist yet
	}
	
	@Override
	public void setDeclaration(User user) {
		this.user = user;
	}
	
	public void setName(String name) {
		this.name = name;
	}
	
	public void setIp(String ip) {
		this.ip = ip;
	}
	
	public void setPassword(String password) {
		this.password = password;
	}
	
	public String getPassword() {
		return password;
	}
</code>
</pre>