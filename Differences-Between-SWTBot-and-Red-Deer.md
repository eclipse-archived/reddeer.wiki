From a new user's perspective, some differences between SWTBot and Red Deer (as of Oct 19, 2012 - remember that the API is still evolving/maturing).

* Red Deer makes it easier to write tests that simply working in SWTBot. The syntax/grammar of Red Deer is easier to use and to read for example:

**SWTBot:**
   `shell = bot.shell("Properties for Task Repository");
   shell.bot().button ("Validate Settings").click();`

**Red Deer:**
   `new DefaultShell("Properties for Task Repository");
   new PushButton("Validate Settings").click();`

* An added benefit of the Red Deer syntax is that Red Deer programs can also be shorter than corresponding SWTBot programs.

* One of the ways in which Red Deer is easier to work with than SWTBot is the Red Deer approach to "default" UI elements. Red Deer enables you to designate a shell as the DefaultShell (org.jboss.reddeer.swt.impl.shell.DefaultShell). Once a DefaultShell is designated, you can access UI elements within that shell without having to qualify the shell as part of the UI element reference. The same is true for default UI elements within a DefaultShell in that you can access them as a DefaultTree, DefaultTable, etc.
