Contribution into RedDeer are made as a standard Pull Requests (PR) which must pass automated verification job and after that is reviewed by one or more RedDeer gatekeepers.

#### Most often issues preventing code from being accepted
* code doesn't fix the problem
* missing tests
* missing javadoc for all public members (except tests)
* duplicate code
* missing issue for the pull request
* multiple commits in the PR
* not linked PR to the issues

#### Standard code contribution flow steps
1. (D) issue is created and assigned to developer (https://github.com/jboss-reddeer/reddeer/issues/)
1. (D) pull request is created/updated and linked to the issues (https://github.com/jboss-reddeer/reddeer/pulls)
1. (A) verification job is triggered (see machydra verification job)
1. (GK) pull request is reviewed (gatekeeper_ prefix is added)
* if needed pull request goes back to developer (dev_ prefix is addded), back to step 2
1. (GK) pull request is pushed to master and closed (https://github.com/jboss-reddeer/reddeer/commits/master)

#### Standard doc contribution flow steps
1. (D) doc issue is created and assigned to developer
1. (D) once doc/wiki page is created rev_ prefix is added
1. (GK) doc is reviewed reviewed (rev_ prefix is removed)
* if needed it goes back to dev, back to step 2
1. (GK) issues is closed

##### Legend
* D - developer/contributor
* A - automated (jenkins, etc.), no user action is needed
* GK - gatekeeper (PR reviewer)

