**Using Red Deer in a Maven Project in Eclipse**

First, install Red Deer into eclipse:

    Help->Install New Software
    Create a new install site referencing this URL:  http://p2-reddeer.rhcloud.com/stable/

And install Red Deer from that site.

Then, in your project's MANIFEST.MF file, add Red Deer to the list of required bundles:

    Require-Bundle: org.jboss.reddeer.swt

Note that, depending on which Red Deer elements you use, you will also have to add Import-Package statements such as these to the MANIFEST.MF file:

    Import-Package: 
    org.jboss.reddeer.swt.impl.button,  
    org.jboss.reddeer.swt.impl.menu, 
    org.jboss.reddeer.swt.impl.shell,
    org.jboss.reddeer.swt.impl.table,
    org.jboss.reddeer.swt.impl.text,
    org.jboss.reddeer.swt.impl.tree
