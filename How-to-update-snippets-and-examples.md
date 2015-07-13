Snippets and examples used in this User guide can be updated automatically. Source code of most of those chunks of code are located in directory snippets inside repository. There are several requirements to update snippets and examples:
* Be sure that snippets and examples are up to date and correct according to RedDeer source code
* Be sure snippets and examples are correctly mapped in snippets/src/org/jboss/reddeer/snippet/SnippetsMapping.xml
* Be sure that RedDeer source code and RedDeer wiki branches are set properly (master branch for both is advised to keep wiki up to date)
* run following maven command from snippets directory (property WORKSPACE_DIRECTORY has to point to a directory containing both RedDeer and RedDeer wiki repo)

``
mvn exec:java -DskipTest -DWORKSPACE_DIRECTORY=/path/to/workspace/
``
* push local RedDeer wiki repo to its remote counterpart