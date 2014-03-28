## API / Abstract
* [PreferencePage](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.jface/src/org/jboss/reddeer/eclipse/jface/preference/PreferencePage.java)

## Implementation
* [RuntimePreferencePage](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.eclipse/src/org/jboss/reddeer/eclipse/wst/server/ui/RuntimePreferencePage.java)

## Test Implementation
* [RuntimePreferencePageTest](https://github.com/jboss-reddeer/reddeer/blob/master/tests/org.jboss.reddeer.eclipse.test/src/org/jboss/reddeer/eclipse/test/wst/server/ui/RuntimePreferencePageTest.java)

## Usage
**Instantiate Runtime Preference Page**
```java
RuntimePreferencePage runtimePreferencePage = new RuntimePreferencePage();
```

**Open Runtime Preferences page**
```java
runtimePreferencePage.open();
```

**Remove all defined runtimes**
```java
runtimePreferencePage.removeAllRuntimes();
runtimePreferencePage.ok();
```

**Add new runtime**
```java
NewRuntimeWizardPage wizardPage = runtimePreferencePage.addRuntime().getFirstPage();
wizardPage.selectType(SERVER_PATH, SERVER_NAME);
wizardPage.getWizardDialog().finish();
runtimePreferencePage.ok();
```

**Get all defined runtimes**
```java
List<Runtime> runtimes = runtimePreferencePage.getServerRuntimes();
```