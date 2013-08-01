# Maven debugging 

Debugging via maven is simple, you just need to run maven with -DdebugPort=<debug_port> like this, for excample

```sh
mvn clean install -DdebugPort=8000
```
and then set your breakpoings and to attach to the running process from IDE 
