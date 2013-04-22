The goal of the Red Deer project is to provide an extendable framework to support building automated Eclipse tests. Red Deer operates the Eclipse user interface so that you can focus on writing tests for your business logic instead of tweaking around low-level eclipse specific tasks like "how to open my view" or "how to find out if the server has already started".

In you Eclipse based IDE you can install RedDeer from one of these p2 update sites:
For for last stable version (0.1)
```
http://p2-reddeer.rhcloud.com/stable/
```
For last development version
```
http://p2-reddeer.rhcloud.com/master/
```

There is a basic simplified RedDeer structure:
[[img/reddeer-schema.png]]

### Project status: current version ** 0.1.0 **
* concept proof (till version <0.0.1-0.0.x), API can change significantly, 
* **-> incubation (since version <0.1-1.0)), API can grow, API changes are possible**
* production (since version >1.0), API will not reduce until next major version