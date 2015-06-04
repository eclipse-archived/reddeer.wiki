## Description
ResultView represents SQL Results view containing results from the executed SQL queries

## Implementation
[ ResultView | https://github.com/jboss-reddeer/reddeer/blob/ccc931622a76c96373af87c2a4ce553971841f47/plugins/org.jboss.reddeer.eclipse/src/org/jboss/reddeer/eclipse/datatools/sqltools/result/ui/ResultView.java ]]

## Tests
* [ResultViewTest | https://github.com/jboss-reddeer/reddeer/blob/fe07ea61756e4fdbb70e4ef7a4084583fa52fe18/tests/org.jboss.reddeer.eclipse.test/src/org/jboss/reddeer/eclipse/test/datatools/ui/ResultViewTest.java

## Usage

**Open view**
```java
ResultView resultView = new ResultView();
resultView.open();
```
**Open view**
```java
ResultView resultView = new ResultView();
resultView.open();
```

**Read all results from SQL ResultView**
```java
List<SQLResults> results = resultView.getResults();
```
**Remove all results**
```java
resultView.removeAllResults();
```
