# Maven debugging 

Debugging via maven is simple, you just need to run maven with -DdebugPort=<debug_port> like this, for example

```sh
mvn clean install -DdebugPort=8000
```
Then set your breakpoints and attach to the running process from IDE 
