Waits are used in case when tests have to wait for some time, event or condition to be passed. Best practice is to use conditional waiting so test continues only in case when specific condition passed so developer can be sure that test is in proper state. Unfortunately there are situation when such a condition doesn't exist. In that case it's fine to create your own Condition. You should not pause test for some fixed time period but this is *not recommended* because it is not reliable solution.

## Conditional waiting
RedDeer imlements these two main wait classes to perform conditional waiting. Optionally timeout for waiting can be specified using [TimePeriod](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.swt/src/org/jboss/reddeer/swt/wait/TimePeriod.java) enum.

If timeout is not specified **TimePeriod.NORMAL** is used as default timeout value.

Both methods throws [WaitTimeoutExpiredException](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.swt/src/org/jboss/reddeer/swt/exception/WaitTimeoutExpiredException.java) when waiting expires for timeout

[WaitUntil](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.swt/src/org/jboss/reddeer/swt/wait/WaitUntil.java)([WaitCondition](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.swt/src/org/jboss/reddeer/swt/condition/WaitCondition.java) condition); - waits until specified condition is fulfilled

[WaitWhile](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.swt/src/org/jboss/reddeer/swt/wait/WaitWhile.java) ([WaitCondition](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.swt/src/org/jboss/reddeer/swt/condition/WaitCondition.java) condition); - waits while specified condition is fulfilled

### Usage

Waits until Shell with Text "Delete Server" is active with default timeout
```java
new WaitUntil(new ShellWithTextIsActive("Delete Server"));
```

Waits while there are running jobs with TimePeriod.LONG timeout
```java
new WaitWhile(new JobIsRunning(), TimePeriod.LONG);
```

In case default behavior of waiting routines is not sufficient then these constructors with more parameters can be used

[WaitWhile](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.swt/src/org/jboss/reddeer/swt/wait/WaitWhile.java) ([WaitCondition](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.swt/src/org/jboss/reddeer/swt/condition/WaitCondition.java) condition,[TimePeriod](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.swt/src/org/jboss/reddeer/swt/wait/TimePeriod.java) timeout, boolean throwWaitTimeoutExpiredException); - waits while specified condition is fulfilled with specified timeout. If **throwWaitTimeoutExpiredException** is true and **timeout** expires [WaitTimeoutExpiredException](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.swt/src/org/jboss/reddeer/swt/exception/WaitTimeoutExpiredException.java) will be thrown

[WaitUntil](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.swt/src/org/jboss/reddeer/swt/wait/WaitUntil.java) ([WaitCondition](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.swt/src/org/jboss/reddeer/swt/condition/WaitCondition.java) condition,[TimePeriod](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.swt/src/org/jboss/reddeer/swt/wait/TimePeriod.java) timeout, boolean throwWaitTimeoutExpiredException); - waits until specified condition is fulfilled with specified timeout. If **throwWaitTimeoutExpiredException** is true and **timeout** expires [WaitTimeoutExpiredException](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.swt/src/org/jboss/reddeer/swt/exception/WaitTimeoutExpiredException.java) will be thrown

## Waiting for exact time period (not recommended)
To pause test for exact time period use static method sleep(millis) of class [AbstractWait](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.swt/src/org/jboss/reddeer/swt/wait/AbstractWait.java). It will put current thread to sleep state for specified time

### Usage
Pauses test for 5 seconds
```java
AbstractWait.sleep(5000);
```
## TimePeriod
[TimePeriod](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.swt/src/org/jboss/reddeer/swt/wait/TimePeriod.java) enum is used to specify common time periods. There are defined couple of enum values in seconds which should be sufficient enough for each purpose. In case that some special time period value is needed static method TimePeriod.getCustom(timeInSeconds) can be used to create TimePeriod.Custom enum with proper time period

### Usage
Creates custom TimePeriod for 10 seconds long time period
```java
TimePeriod.getCustom(10);
```