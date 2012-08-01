For logging purposes Red Deer uses [Apache Commons Logging library](http://commons.apache.org/logging/).

Here are instruction for common usage of logging within Red Deer project:

1. Add org.apache.commons.logging plugin to Red Deer plugin dependencies within MANIFEST.MF file of Red Deer plugin where logging is needed.

2. Insert creating of Log instance into the class where logging is going to be used. Define Log instance as `private` or `protected` and use enclosing class or `this.getClass()` as parameter for method `LogFactory.getLog(<class>)` e.g.

    `protected final Log logger = LogFactory.getLog(this.getClass());`

3. Use methods of Log instance as appropriate.