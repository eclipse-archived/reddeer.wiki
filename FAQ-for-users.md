# FAQ for users

### How do I provide any actions after workbench is created or before it is closed?
Red Deer does not provide any special support except for what already provides JUnit itself - extend the RedDeerSuite and override its run method. There you can close usage dialogs, welcome screen or do any cleanup before shutdown.


    public class MyTestSuite extends RedDeerSuite {

        public MyTestSuite(Class<?> clazz, RunnerBuilder builder)
                        throws InitializationError {
                super(clazz, builder);
        }

        @Override
        public void run(RunNotifier notifier) {
                // close usage dialog

                super.run(notifier);

                // cleanup workspace
        }
    }
