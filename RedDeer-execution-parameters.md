### Debugging parameters
| Parameter | Default value | Type | Description | Source |
| ------ | ----------- | ----------- | ----------- | ----------- |
| logDebug | true | boolean | If true log contains debug and trace messages | ExecutionSettings |
| pauseFailedTest | true | boolean | When test fails it pauses next execution until return is pressed | ExecutionSettings | recordScreenCast | false | boolean | Record screencast of test execution when true  | RequirementsRunner |


### JUnit extensions
| Parameter | Default value | Type | Description | Source |
| ------ | ----------- | ----------- | ----------- | ----------- |
| reddeer.close.shells | true | boolean | Closes all shells, if not successful test fails | CloseAllShellsExt |

### Tycho
| Parameter | Default value | Type | Description | Source |
| ------ | ----------- | ----------- | ----------- | ----------- |
| debugPort | not set | int | Allows remote debugging on given port | Tycho |
