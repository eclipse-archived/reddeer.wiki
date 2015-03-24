# How to Run Red Deer Tests in a Jenkins Environment

##Maven Options Specific to Red Deer
If you want to change any of the default Red Deer properties for your test, you must set them in the maven goal definition. The Red Deer properties and their default values are:

* logDebug, true
* pauseFailedTest, false
* logMessageFilter, ALL
* reddeer.close.welcome.screen, true
* reddeer.close.shells, true
* reddeer.disable.maven.download.repo.index.on.startup, true
* captureScreenshot, true
* recordScreenCast, false
* relativeScreenshotDirectory, null (change this to move the screenshot directory)

For example:  -DrecordScreenCast=false

## Pom File Settings, MANIFEST.MF File Settings
No changes are required to these files. The same settings used to run Red Deer tests from a shell are used when Red Deer tests are run in Jenkins.
