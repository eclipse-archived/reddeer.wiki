The goal of the Red Deer project is to provide an extendable framework to support building automated Eclipse tests. Red Deer operates the Eclipse user interface so that you can focus on writing tests for your business logic instead of tweaking around low-level eclipse specific tasks like "how to open my view" or "how to find out if the server has already started".

In you Eclipse based IDE you can install RedDeer from one of these p2 update sites:
For for last stable version (0.1) - Juno 
```
http://p2-reddeer.rhcloud.com/stable/
```
For last development version - Kepler
```
http://download.jboss.org/jbosstools/builds/staging/RedDeer_master/all/repo/
```

There is a basic simplified RedDeer structure:
[[img/reddeer-schema.png]]

Note that RedDeer is still in incubation phase until version 1.0 so API can change between each version. 