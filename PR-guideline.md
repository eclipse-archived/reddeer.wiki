Contribution into RedDeer are made as standard Pull Requests (PR) which must pass automated verification job and after that are reviewed by one or more RedDeer gatekeepers.

#### There are mostly these issues preventing code from being accepted
* missing tests
* missing javadoc for all public members
* duplicate code
* missing issue for the pull request

#### There are simple steps describing standard contribution flow:
1. issue is created (https://github.com/jboss-reddeer/reddeer/issues/)
1. pull request is created / updated (https://github.com/jboss-reddeer/reddeer/pulls)
1. verification job is triggered (see machydra verification job)
1. pull request is reviewed (<gatekeeper_username>_ prefix is added)
* if needed pull request goes back to developer (dev_ prefix is addded), back to step 2
1. pull request is pushed to master (https://github.com/jboss-reddeer/reddeer/commits/master)



