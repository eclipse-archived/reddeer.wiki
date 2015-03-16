There might be various reasons why you would like to be able to inject some code before and after syncExec processing which is used to run some more or less individual operations in UI thread. RedDeer uses its own syncExec() implementation wrapping SWT Display.syncExec(). Now interceptors are introduced so everyone can implement own custom interceptor around UI actions that are called synchronously. 

Possible usage might be:
* bug diagnostic
* performance diagnostic
* additional
* etc. 


