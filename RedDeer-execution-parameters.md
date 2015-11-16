Note: since 0.8 all RD properties must start with reddeer.* prefix. 
### Test run parameters
| Parameter | Default value | Type | Description | Source |
| ------ | ----------- | ----------- | ----------- | ----------- |
| reddeer.time.period.factor | 1.0 | float number | increases or decreases wait time in wait conditions | TimePeriod |

### Debugging parameters
| Parameter | Default value | Type | Description | Source |
| ------ | ----------- | ----------- | ----------- | ----------- |
| reddeer.logMessageFilter | ALL | pipe separated string | filters log messages according to settings. Possible values are ``` none,trace,debug,error,warn,info,step,error,fatal,all ```. Values are not case sensitive.
| reddeer.logLevel | ALL | string | filters log messages according to settings. Possible values are ``` none,trace,debug,error,warn,info,step,error,fatal,all ```. Values are not case sensitive. | ExecutionSettings |
| reddeer.pauseFailedTest | false | boolean | When test fails it pauses next execution until return is pressed | ExecutionSettings |
| reddeer.recordScreenCast | false | boolean | Record screencast of test execution when true  | RequirementsRunner |
| reddeer.relativeScreenshotDirectory | not set | String | Captures screenshot of failed jobs into given directory | CaptureScreenshot | 
|reddeer.captureScreenshot| not set | String | If set to "true" or null then screenshots are being captured. Otherwise screenshots are not taken.|CaptureScreenshot|


### JUnit extensions
| Parameter | Default value | Type | Description | Source |
| ------ | ----------- | ----------- | ----------- | ----------- |
| reddeer.config | undefined | string | Sets directory containing RedDeer requirement configuration(s) |
| reddeer.close.shells | true | boolean | Closes all shells, if not successful test fails | CloseAllShellsExt |
| reddeer.close.welcome.screen | true | boolean | Closes welcome screen if true | CloseWelcomeScreenExt |
| reddeer.disable.maven.download.repo.index.on.startup | true | boolean | Disables downloading maven repository when set to true | DoNotDownloadMavenIndexesExt |
| reddeer.set.open.associated.perspective | never | string | Controls behavior of opening of associated perspective when project is created | SetOpenAssociatedPerspectiveExt |

### Tycho
| Parameter | Default value | Type | Description | Source |
| ------ | ----------- | ----------- | ----------- | ----------- |
| debugPort | not set | int | Allows remote debugging on given port | Tycho |


Default RedDeer execution parameters values for new RedDeer Test run configuration could be specified via [User Profile](User-Profile)
