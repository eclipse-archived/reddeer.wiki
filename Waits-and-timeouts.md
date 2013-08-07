Waits are used in case when tests have to wait for some time, event or condition to be passed. Best practice is to use conditional waiting so test continues only in case when specific condition passed so developer can be sure that test is in proper state. Unfortunately there are situation when such a condition doesn't exist. In that case it's fine to pause test for some fixed time period.

### Conditional waiting
RedDeer imlements these two main wait classes to perfor conditional waiting

[WaitUntil](https://github.com/jboss-reddeer/reddeer/blob/master/org.jboss.reddeer.swt/src/org/jboss/reddeer/swt/wait/WaitUntil.java)([WaitCondition](https://github.com/jboss-reddeer/reddeer/blob/master/org.jboss.reddeer.swt/src/org/jboss/reddeer/swt/condition/WaitCondition.java) condition); - waiting until specified condition is fulfilled

[WaitWhile](https://github.com/jboss-reddeer/reddeer/blob/master/org.jboss.reddeer.swt/src/org/jboss/reddeer/swt/wait/WaitWhile.java) ([WaitCondition](https://github.com/jboss-reddeer/reddeer/blob/master/org.jboss.reddeer.swt/src/org/jboss/reddeer/swt/condition/WaitCondition.java) condition); - waiting while specified condition is fulfilled