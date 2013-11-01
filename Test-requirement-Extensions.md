Work in progress...

Requirements are easy to use and also easy to write. This article is a tutorial in which you learn how to write your own requirements.

It is assumed that you have [basic informations about requirements](https://github.com/jboss-reddeer/reddeer/wiki/Write-minimal-requirement). See also [more informations about requirements](https://github.com/jboss-reddeer/reddeer/wiki/Requirements)

## Creating requirement

Let's create simple requirement that will assure that Console View is opened.

1. The first step is pretty obvious - create java class.
```java
package requirements;

```
2. The second step is to create annotation that will represent our action.
```java
test
```
3. Each annotation requirement class must implement [Requirement<T> interface](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.junit/src/org/jboss/reddeer/junit/requirement/Requirement.java). So the next step is to implement this interface. It consists of 3 methods. The generic parameter T will be our annotation created in previous step.
```java
test
```
4. Now we finally implement desired action.
```java
test
```
5. The last step is to implement remaining methods.
```java
test
```


See also [Requirements page](https://github.com/jboss-reddeer/reddeer/wiki/Requirements) and [Test configuration page](https://github.com/jboss-reddeer/reddeer/wiki/Tests-configuration)