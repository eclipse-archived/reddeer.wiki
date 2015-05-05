Contributions to RedDeer are welcomed. Submit your changes via a Pull Request (PR). All submitted PRs are automatically tested for verification and passed PRs are then reviewed by our gate keepers before merging.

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

