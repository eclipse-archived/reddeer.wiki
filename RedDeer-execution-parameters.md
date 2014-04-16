### Debugging parameters
| Parameter | Default value | Description | source |
| ------ | ----------- | ----------- | ----------- |
| logDebug | true | If true log contains debug and trace messages | ExecutionSettings |
| pauseFailedTest | true | When test fails it pauses next execution until return is pressed | ExecutionSettings | recordScreenCast | false | Record screencast of test execution when true  | RequirementsRunner |


### JUnit extensions
| Parameter | Default value | Description | source |
| ------ | ----------- | ----------- | ----------- |
| reddeer.close.shells | true | Closes all shells, if not successful test fails | CloseAllShellsExt |

### Tycho
| Parameter | Default value | Description | source |
| ------ | ----------- | ----------- | ----------- |
| debugPort | disabled | Allows remote debugging on given port | Tycho |
