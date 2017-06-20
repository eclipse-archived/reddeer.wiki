- [What are requirements?](#what-are-requirements)
  - [Requirements types](#requirements-types)
  - [How to use requirements](#how-to-use-requirements)
  - [Requirements and test suites](#requirements-and-test-suites)
- [Implementing a new requirement](#implementing-a-new-requirement)
- [Configurable requirements](#configurable-requirements)
  - [Restricting configurations for test execution](#restricting-configurations-for-test-execution)
    - [Requirement matchers](#requirement-matchers)
- [Requirements under the hood](#requirements-under-the-hood)
  - [Requirement configuration pool and instantiations of configurations](#requirement-configuration-pool-and-instantiations-of-configurations)
  - [Implementing a new configuration reader](#implementing-a-new-configuration-reader)

# What are requirements?
Requirements are one of the most important part of RedDeer. Usually, when you want to execute tests, you need an environment in proper state, you need something to be set etc. Basically, you require a specific state, specific actions to be taken before your tests execute. And for that there are requirements.

Requirements are annotation driven setup of test environment. It is executed before run of `@BeforeClass` and `@Before` methods. You can inject requirements to your test class to use theri fields and methods.

## Requirements types
There are 2 basic types of requirements:
- **basic requirement** - implements interface `org.eclipse.reddeer.junit.requirement.Requirement<T extends Annotation>`. There are several default requirements of such type, e.g. AutoBuildRequirement (to turn on/off auto building), CleanWorkspaceRequirement (remove all projects from workspace), CloseAllEditorsRequirement and many more
- **configurable requirement** - implements interface `org.eclipse.reddeer.junit.requirement.ConfigurableRequirement<T extends RequirementConfiguration, K extends Annotation>`. Such requirements use additional configuration obtained from a configuration file. There are several default configurable requirements such as ServerRequirement, DatabaseRequirement, PropertyRequirement and many others. For more information see [configurable requirements](#configurable-requirements)

## How to use requirements
Following example of test class demonstrates how to use basic and configurable requirements on a test class
```java
@CleanWorkspace
@Database(name="mysql")
@ApacheTomcatServer
public class MyUltimateTest { 
... 
@RequirementRestriction
public static Matcher getRestrictionMatcher() {
  return new RequirementVersionMatcher(DatabaseConfiguration.class, "version", ">2.0"));
}
...
}
```

## Requirements and test suites
Requirements does not only modify you test environment but they change test suites for execution as well. For every set of **configurable** requirements there is a special suite constructed. For a class with 2 configurable requirements, each of them having 2 available configurations, there are 4 suites in total. It is possible to [restrict a suitable configuration for a test class](#restricting-configurations-for-test-execution) Let's have a look at example. We have a configuration file with 2 servers and 2 databases configuration in it, and we have following test classes
```java
@Database(name="mydb")
@ApacheTomcatServer
public class TestClass1 {...}
```
```java
@Database(name="mydb")
@ApacheTomcatServer
public class TestClass1 {...}
```
This will result into execution of 4 test suites with combinations of servers and databases (Cartesian product):
```
DB1-SRV1
  TestClass1
  TestClass2
DB1-SRV2
  TestClass1
  TestClass2
DB2-SRV1
  TestClass1
  TestClass2
DB2-SRV2
  TestClass1
  TestClass2
```
Have in mind that this is true only for configurable requirements. Other requirement implementing Requirement interface does not affect amount of test suites.

# Implementing a new requirement
To successfully implement a new requirement, there is a list of tasks or more like requirement pattern to be done:
- **requirement annotation** 
    - each requirement implementing a requirement interface must have an annotation for requirement declaration
    - annotation **have to be** in the same class as a requirement and must be public (due to logic how requirements are obtained and processed)
    - annotation can contain some elements... These elements could be perceived as static set up of a requirement
    - annotation has to be annotated with `@Retention(RetentionPolicy.RUNTIME)` and `@Target(ElementType.TYPE)` (due to logic how requirements are obtained and processed)
- **implementation of interface methods** - all methods from a requirement interface should be implemented, if possible

There are additional steps for configurable requirements:
- **MANIFEST.MF has to register buddy** - a plugin where you have an implementation of a configurable requirement, you have to add `Eclipse-RegisterBuddy: org.eclipse.reddeer.junit` to you MANIFEST.MF file in the same plugin. This is necessary due to how requirements are processed (OSGi classloaders and instantiating of requirements)
- **configuration file** - there should be a configuration file for tests execution. For now json configuration files are supported.

# Configurable requirements
Configurable requirements uses configuration file for their configuration. Configuration file is passed to tests via property `-Drd.config=/path/to/my/config`. Values from a file are mapped (deserialized) to an object of requirement's configuration. Requirement configuration has to have fields with their setters and getters for successful deserialization. E.g. for a class org.my.package.MyRequirementConfiguration with fields `value` and `name` the following json if valid configuration file
```json
{ "org.my.package.MyRequirementConfiguration" : [
  { 
    "name" : "myname1",
    "value" : "value1"
  }, 
  {
    "name" : "myname2",
    "value" : "myvalue2"
  }
]}
```
Notice, that the first key/name has to be fully qualified class name. Then there is an array of objects consisting of key values pairs of the class fields.

## Restricting configurations for test execution
Usually there is a configuration file with plenty of configurations. Some time we don't want to run a specific test class with all of those configuration. In such cases we can restrict which configurations should be used for test execution by implementing a **public static method returning a matcher and annotated with `@RequirementRestriction`**. Then, in the moment of building test suites, only configurations matching a returned matcher will be used for a test class.
### Requirement matchers
There are 2 basic requirements matcher useful for restricting configurations.
- **RequirementRegexMatcher** - takes a regex to match a field/attribute of a requirement configuration
- **RequirementVersionMatcher** - takes a string representation of version to match a version attribute of a requirement configuration. See javadoc of RequirementVersionMatcher to find out how to use version matcher.
You can also implement your own requirement matcher by extending abstract matcher `org.eclipse.reddeer.junit.requirement.matcher.RequirementMatcher`


# Requirements under the hood
This section contains several more advanced topics.

## Requirement configuration pool and instantiations of configurations
Configurations from a configuration file are built for a test run. This happens when a suite is built and it is one time action. Keep this in mind when working on tests/extending functionality of builders, runners, configuration pool and configuration readers in RedDeer JUnit plugin. There is a static method `RequirementConfigurationPool#destroyPool` which could come handy at some point.

## Implementing a new configuration reader
For now, there is only JSON configuration reader. But that's not final. You can implement your own reader by contributing to RedDeer and implementing interface `org.eclipse.reddeer.junit.internal.configuration.reader.ConfigurationReader` in RedDeer JUnit plugin and adding few lines of code to RequirementConfigurationPool#initRequirementConfigurationPool. If you decide to go for a dynamically constructed requirements configurations from a configuration file, check `JSONConfigurationReader#loadClass(String className)` method. It will spare you of much pain.