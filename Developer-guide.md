# Contributing to RedDeer
Contributions to RedDeer are welcomed. There are few tasks which have to take place before submitting a commit to RedDeer. First one is importing RedDeer to your workspace in Eclipse. Second one is processing your commit as a pull request. Please follow and respect this workflow to let your commit be merged to RedDeer successfully.

##  Import RedDeer to Eclipse
Right before start of developing RedDeer it is necessary to import RedDeer to Eclipse workspace. At first clone RedDeer git repository and import RedDeer to Eclipse as maven project. When import is done, prompt install additional plugins is shown. Install all those following plugins to your Eclipse:
* maven-clean-plugin
* tycho-compiler-plugin
* tycho-packaging-plugin

There are more steps to be completed before starting contributing to RedDeer:
* Install SWTBot to Eclipse from http://download.eclipse.org/technology/swtbot/releases/latest/ to your eclipse
* Install Graphiti to Eclipse from http://download.eclipse.org/graphiti/updates/0.11.3
* Add mockito to your target platform
 * Go to http://download.eclipse.org/tools/orbit/downloads
 * Find and download mockito plugin (the one with higher version) to some folder (e.g. ~/tp/plugins/mockito)
 * In Eclipse, open workbench preference dialog and select preference page Plug-in Development -> Target and add locations of mockito plugin to the existing target platform

## Submitting a contribution
Now you are ready to create a contribution. At first fork RedDeer repo. Select an existing issue or create your own if you have found any place for improvement. Create a new branch for this issue. There should be precisely one commit per issue and commit message should reflect to which issue it belongs. Remember to use descriptive message of commit, what does it really solve. Example of commit message:

`"Fixes select method of TreeItem (fixes #12345)".`

Once the commit is pushed to your branch, convert issue to pull request using hub from command line:
`hub pull-request -i 12345`

#### Most often issues preventing code from being accepted
1. Code doesn't fix the problem.
1. Missing tests.
1. Missing javadoc for all public members (except tests).
1. Duplicate code.
1. Missing issue for the pull request.
1. Multiple commits in the PR.
1. Not linked PR to the issues.
1. Multi-purpose PR or PR with additional source code re-formatting.
1. Commit message is missing "(fixes #ID)" or similar accepted construction.
1. Code doesn't comply with [[ RedDeer Checkstyle settings | https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.common/resources/reddeer_checkstyle.xml ]].

#### Standard code contribution flow steps
1. (D) issue is created and assigned to developer (https://github.com/jboss-reddeer/reddeer/issues/).
1. (D) pull request is created/updated and linked to the issues (https://github.com/jboss-reddeer/reddeer/pulls).
1. (A) verification job is triggered automatically (see machydra verification job).
  * if you need to execute it later again, just add "retest this please" as a pull request comment
1. (D) when verification job is ok then add rev_ prefix
1. (GK) pull request is reviewed ([gatekeeper]_ prefix is added).
* If needed pull request goes back to developer prefix is removed, back to step 2
1. (GK) pull request is pushed to master (https://github.com/jboss-reddeer/reddeer/commits/master).
1. (GK) if issue iissue is closed but not , comment "PTM" or "Pushed to master" is added.
1. (GK) [gatekeeper]_ prefix is removed.
1. (D|GK) Whoever closes issue without applying PR must add clarification comment why closing

#### Standard doc contribution flow steps
1. (D) Doc issue is created and assigned to developer.
1. (D) Once doc/wiki page is created/modified review_required label is added. Doc/wiki page is waiting for a review.
1. (DR) Doc/wiki page is reviewed ([docReviewer]_ prefix is added).
1. (DR) If there is still some work to do, [docReviewer]_ prefix and review_required label are removed. Go back to step 2.
1. (DR) [docReviewer]_ prefix is removed and issue is closed.

##### Legend
* D - developer/contributor
* A - automated (jenkins, etc.), no user action is needed
* GK - gatekeeper (PR reviewer)
* DR - Documentation reviewer

