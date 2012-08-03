For logging purposes Red Deer uses [Apache Log4J library](http://logging.apache.org/log4j).

Here are instruction for common usage of logging within Red Deer project:

1. Add org.apache.log4j plugin to Red Deer plugin dependencies within MANIFEST.MF file of Red Deer plugin where logging is needed.

2. Add this line to the same MANIFEST.MF file `Eclipse-RegisterBuddy: org.apache.log4j`

3. Add Log4J configuration file named log4j.xml to src subdirectory of Red Deer plugin. Example of simple log4j.xml can be found [here](https://github.com/jboss-reddeer/reddeer/blob/master/org.jboss.reddeer.swt/src/log4j.xml).    

4. Insert creating of Logger instance into the class where logging is going to be used. Define Logger instance as `private` or `protected` and use enclosing class or `this.getClass()` as parameter for method `Logger.getLogger(<class>)` e.g.

    `protected final Logger log = Logger.getLogger(this.getClass());`

5. Use methods of Log instance as appropriate.