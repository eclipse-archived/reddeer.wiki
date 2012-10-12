The goal of the Red Deer project is to provide an extendable framework to support building automated Eclipse tests. Red Deer operates the Eclipse user interface so that you can focus on writing tests for your business logic instead of tweaking around low-level eclipse specific tasks like "_how to open my view_" or "_how to find out if the server has already started_".

Red Deer is divided into several layers. This design allows you to use the framework to test pure SWT applications as well as Eclipse plugins. The layers are: 
* SWT layer - capable of finding and operating SWT widgets. At present, this layer is based on SWTBot library, however, this might change in the future
* JFace layer - contains classes for operating JFace components, e.g. WizardDialog or PreferencePage
* Workbench layer - contains classes for operating components specific to Eclipse e.g. View
* Eclipse layer - contains classes capable for operating concrete Eclipse parts - PackageExplorer, ServersView etc. 

Red Deer also includes a JUnit component to enable you to organize your tests and to define configuration prerequisites required by the tests. 

In addition, Red Deer is designed to be easily extensible so that you can not only make use of default behaviour, you can extend any class and modify it. 

Here's a short example of Red Deer's API:

<pre><code>ServersView serversView = new ServersView();
Server server = serversView.getServer("My Server");
server.start();
</code></pre>
Note that you do not have to worry to wait for the server to start - the framework will take care of it for you so you can focus on your test logic!


## User section<a name="users">&nbsp;</a>
## User section
* [Getting started] (https://github.com/jboss-reddeer/reddeer/wiki/Getting-Started)
* [Preparing test requirements](https://github.com/jboss-reddeer/reddeer/wiki/Requirements)
* Usage
  * [Wizards](https://github.com/jboss-reddeer/reddeer/wiki/Wizards)
  * [SWT components](https://github.com/jboss-reddeer/reddeer/wiki/SWT-Layer-usage)
* [FAQ for Users] (https://github.com/jboss-reddeer/reddeer/wiki/FAQ-for-users)

## Contributors section
* [General guidelines](https://github.com/jboss-reddeer/reddeer/wiki/General-guidelines)
* Howto contribute to (TBD)
  * [JUnit component](https://github.com/jboss-reddeer/reddeer/wiki/JUnit)
  * [SWT Layer](https://github.com/jboss-reddeer/reddeer/wiki/SWT-Layer-details-for-contributors)
  * JFace Layer
  * Workbench Layer
  * Eclipse Layer
    * [Views] (https://github.com/jboss-reddeer/reddeer/wiki/Views)

* [Logging in Reddeer] (https://github.com/jboss-reddeer/reddeer/wiki/Logging-Usage)

* FAQ for contributors (TBD)


 