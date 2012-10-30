# Red Deer - Questions and Answers

## Why was the Red Deer Project Started?
The primary goal of Red Deer is to overcome problems and limitations in creating automated tests with SWTBot. 

## Is Red Deer Eclipse Specific? Can I use it for Non-Eclipse SWT Tests?
Red Deer is in the early stages of its develoment. The initial releases of Red Deer will focus on eclipse-based tests. In the future, Red Deer will support automated tests for all SWT-based applications. 

## Does Red Deer Replace SWTBot and our SWTBot Extensions? Do I have to Re-Write all my Bot Tests?
Your existing SWTBot tests, including tests that rely on the SWTBot extensions are safe. Red Deer can be used with or without SWTBot.

## Why are we building something new instead of contributing fixes to SWTBot?
We wanted a new design, to resolve issues inherent in SWTBot (for example, difficulties in accessing widget context menus), based on our experience of building tests with SWTBot.

Which JBossTools Tests Use Red Deer?
* Red Deer is meant to be used for new JBossTools integration/functional tests. Unit tests will continue to use SWTBot.

How is Red Deer Packaged? 
* RedDeer is "packaged" as an update site: http://p2-reddeer.rhcloud.com/stable/
* For now, each test will be aware of RedDeer dependencies it's not in parent pom as not every test uses it.
* Red Deer is available at: https://github.com/jboss-reddeer/
Can I access Multiple Versions of Red Deer?
* Yes, there are update sites for master branch (development), stable branch and releases (git tags). See http://p2-reddeer.rhcloud.com
What are the Future Plans for Red Deer Releases? 
* Point releases will happen each 2-3 months
* The current release is version 0.3 (November 2012)
* The next planned release is Version 0.4 - this release will implement: ?????
Where Can I Learn More?
* https://github.com/jboss-reddeer/reddeer/wiki/Getting-Started
