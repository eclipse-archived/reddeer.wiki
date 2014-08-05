# API/Abstract
* [IBeforeTest](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.junit/src/org/jboss/reddeer/junit/extensionpoint/IBeforeTest.java)
* [Before Test extension point schema definition](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.junit/schema/org.jboss.reddeer.junit.before.test.exsd)
* [IAfterTest](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.junit/src/org/jboss/reddeer/junit/extensionpoint/IAfterTest.java)
* [After Test extension point schema definition](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.junit/schema/org.jboss.reddeer.junit.after.test.exsd)

# Implementation(s)
* [CloseWelcomeScreenExt - Before Test Extension](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.junit.extension/src/org/jboss/reddeer/junit/extension/before/test/impl/CloseWelcomeScreenExt.java)
* [DoNotDownloadMavenIndexesExt - Before Test Extension](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.junit.extension/src/org/jboss/reddeer/junit/extension/before/test/impl/DoNotDownloadMavenIndexesExt.java)
* [CloseAllShellsExt - After Test Extension](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.junit.extension/src/org/jboss/reddeer/junit/extension/after/test/impl/CloseAllShellsExt.java)

# Usage
JUnit test extensions are actions automatically invoked before or after each and every test is run. They should replace using JUnit annotations \@After and \@Before for actions invoked for every test. JUnit extensions are implemented via [IBeforeTest](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.junit/src/org/jboss/reddeer/junit/extensionpoint/IBeforeTest.java) and [IAfterTest](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.junit/src/org/jboss/reddeer/junit/extensionpoint/IAfterTest.java) extension points defined within [org.jboss.reddeer.junit](https://github.com/jboss-reddeer/reddeer/tree/master/plugins/org.jboss.reddeer.junit) plugin