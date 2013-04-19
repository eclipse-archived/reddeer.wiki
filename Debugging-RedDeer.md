From time to time you can observed unexpected behavior that is not caused by your code but by a bug in RedDeer itself. This chapter covers some basic approaches of howto find a problem and gather enough information for issue reporting or fixing a problem

## Find error in common log
There is a standard RedDeer log produced on in your primary output (either terminal or Eclipse console view).
```
INFO [thread][class] Log message-1
INFO [thread][class] Log message-n
...
ERROR [thread][class] Something bad and unexpected happened
INFO [thread][class] Log message-n+1
```
## Enable and see debug log
```
DEBUG [thread][class] Debug message
...
```



