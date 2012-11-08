This document describes some guidelines that you should take into account when contributing to Red Deer project. 

## Basic rules for contribution:

### JavaDoc
Please do not forget to comment classes. Sometimes it seems obvious for you but other developers might be confused by what is the class for. Especially abstract classes should all be commented. 

You might consider these points while writing comments:
* usage and purpose of the class
* explanation of how the class relates to the Eclipse UI
* link some other classes that might be related (for example Project and ProjectExplorer)

### Wiki
* When you implementing new feature or new API or doing major changes, create or update instruction for users https://github.com/jboss-reddeer/reddeer/wiki/For-Users

### SWTBot usage
* if you know there are issues while using SWTBot it's highly recommended to reimplement it without any SWTBot dependencies
* if it' easy to implement something without SWTBot usage you should be encouraged to do it
* by default higher layers like eclipse and specific layers like direct and junit should not use SWTBot API at all

### Exception handling
* if possible you should use unchecked Exceptions specific for layer you're using, like SWTLayerException, etc. 

### Logging
* provide a good logging for particular actions 
    * info (user readable information like "TreeItem 'Project1' is selected"
    * debug (for internal information like "Subitem matches string 'src')
    * error, typically used before throwing an exception if needed "Cannot add a new Server 'AS7 Server'"

### Testing of Red Deer
* each added functionality has to be tested
* new tests has to be placed respectively to *.test plugin
* new test should extend [org.jboss.reddeer.swt.test.RedDeerTest.java](https://github.com/jboss-reddeer/reddeer/blob/master/org.jboss.reddeer.swt.test/src/org/jboss/reddeer/swt/test/RedDeerTest.java)