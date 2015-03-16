There might be various reasons why you would like to be able to inject some code before and after syncExec processing which is used to run some more or less individual operations in UI thread. RedDeer uses its own syncExec() implementation wrapping SWT Display.syncExec(). Now interceptors are introduced so everyone can implement own custom interceptor around UI actions that are called synchronously. 

Possible usage might be:
* bug diagnostic
* performance diagnostic
* additional
* etc. 

Implementing own interceptor is easy as implementing single interface ISyncInterceptor in this case
```java

	class TestInterceptor implements ISyncInterceptor {

		@Override
		public void beforeSyncOp() {
			log.info("Test interceptor before code performed");
		}

		@Override
		public void afterSyncOp() {
			log.info("Test interceptor after code performed");
		}
	}

Code in beforeSyncOp is by default in you curren (working) thread. But you can call also code in UI thread by calling Display.syncExec(). You don't have to be worry about infinite loop there as interceptors are not called from interceptors itself. If you need to analyze your interceptor code by another interceptor you just need to execute it outside interceptor and use proper interceptor to analyze it or multiple of them. 




