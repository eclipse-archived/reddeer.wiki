RedDeer User Guide is under construction now!

## Getting started

### RedDeer Installation

**Installing Red Deer**

_Note that the URLs and version numbers included in these instructions will change as bew versions of Red Deer become available._

Prerequisites: 
* You will need git (http://git-scm.com) and maven (http://maven.apache.org/) (and Java) to be installed before you install Red Deer.

And, you will have to configure maven's settings.xml to:


   
    <settings>
        <profiles>
            <profile>
                <id>jboss-maven-repos</id>
                <repositories>
                <repository>
                    <id>jboss-releases</id>
                    <url>https://repository.jboss.org/nexus/content/repositories/releases</url>
                    <releases>
                        <enabled>true</enabled>
                    </releases> 
                </repository>
                <repository>
                    <id>jboss-snapshots-repository</id>
                    <url>https://repository.jboss.org/nexus/content/repositories/snapshots/</url>
                    <snapshots>
                        <enabled>true</enabled>
                    </snapshots> 
                </repository>
            </repositories>
            </profile>
        </profiles>
        <activeProfiles>
            <activeProfile>jboss-maven-repos</activeProfile>
        </activeProfiles>
    </settings>



**Building Red Deer from Source**

First, get a copy of the Red Deer source code:

    git clone https://github.com/jboss-reddeer/reddeer.git

Then, build Red Deer:

    cd reddeer
    mvn clean install

Red Deer's .jar file will be created in the target directory.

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




* Test execution of imported examples
* Write and run your first minimal functional test
* Write your own RedDeer API for your tests
* Write minimal requirement
* Write complex requirement with own schema

## Simplified reference guide
### JUnit
This provides runners and configuration support for your functional tests 
* Runner
* Suite
* Configurations

### Fundamentals
This section provides basic understanding of basic building stones of lo-level RedDeer
* Matchers
* Conditions
* Exceptions

### Lo-Level API (SWT Layer)
This API is usable for building your own RedDeer API for 3rd party plugins or for unsupported Eclipse UI parts
* [[Button]]
* CLabel
* Combo
* Label
* Menu
* Shell
* Tab
* Table
* ToolBar
* Tree

### JFace Abstracts
This provides basic abstract for writing specific implementations of:
* Import/Export Wizards

### Hi-Level API (Eclipse Layer)
This is key API for building functional tests by using RedDeer 
* Database Connection Profiles
* Wizards
  * New Project
  * New File
  * New Java Class Wizard
  * New Java Project Wizard
  * Project Import
* Views
  * Package Explorer
  * Project Explorer
  * Browser View
  * Console View
  * Problems View
  * Outline View
  * Error Log View
  * Servers View
* Preferences 
  * Runtimes Prefereces

### Test Requirement extensions
Requirement extensions provides user friendly support for some common operations used in your tests (like prerequisites and specific tasks)
* Clean Workspace

### RedDeer UI Tooling
RedDeer provides UI tooling for more comfortable running and generating RedDeer tests and projects
* RedDeer Project Wizard
* RedDeer Runner
* RedDeer Recorder - not yet included

### Other framework support
* Selenium - not yet included
* GEF - not yet included
* Zest - not yet included

### Other tools, utils and integration
* Maven execution - not yet included
* Howto run RedDeer tests in Jenkins environment

### Advanced topics
* Howto build RedDeer

