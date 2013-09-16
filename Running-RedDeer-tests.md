There are basically two ways to run RedDeer test (at least two fully supported ways):
* Run tests using RedDeer runner directly from eclipse
* Run RedDeer tests via maven

### Using RedDeer runner directly from eclipse
If you've created your test plugin as "File -> New -> Other... -> New RedDeer Test Plug-in" you should be able to execute the test by right clicking the project and selecting "Run as... -> RedDeer Test":
[[img/RunAsRedDeer.png]]

This is sufficient for basic tests without configuration. For tests needing some configuration, one needs to open "Run Configurations", crate and set up RedDeer Test configuration:
[[img/RunConfigurations.png]]

If you want to run just one test suite, select that test suite in _Test class_ field as it's shown in the screenshot above. Be sure to set _Test runner_ to _JUnit4_ otherwise you won't be able to set your test suite in _Test class_ field.

Path to test configuration files are configured by `reddeer.config` property. This property can be set up on _Arguments_ page of _Run Configurations_ window in _VM Arguments_ section (along with other VM arguments) like so:

`-Dreddeer.config=/path/to/configuration/files`

###Running tests using maven