Creating connection profiles in Red Deer is done in 2 steps

1. Creating a driver definition
1. Creating the database connection profile itself

### Driver Definition
The driver definition is created from preference page

```java
DriverDefinitionPreferencePage preferencePage = new DriverDefinitionPreferencePage();
preferencePage.open();
DriverDefinitionWizard wizard = preferencePage.addDriverDefinition();
DriverDefinitionPage page = wizard.getFirstPage();
page.selectDriverTemplate("HSQLDB JDBC Driver", "1.8");
page.setName("Test HSLQDB Driver");
page.addDriverLibrary(new File("hsqldb-1.8.0.10.jar").getAbsolutePath());
wizard.finish();
preferencePage.ok();
```

### Database Connection Profile
The easiest way how to create a connection profile is to use a help class _org.jboss.reddeer.eclipse.datatools.ui.DatabaseProfile_. Using this class you can set the following properties

* name
* database
* hostname
* port
* username
* password
* vendor
* url

and then creating the database connection profile is very easy

```java
ConnectionProfileWizard wizard = new ConnectionProfileWizard();
wizard.open();
wizard.createDatabaseProfile(databaseProfile);
```

### Database Vendors
Currently we support the following vendors

* Oracle
* SQL Server

If you need to support another vendor, just create appropriate _ConnectionProfileDatabasePage_ and add it as follows

```java
public class TeiidConnectionProfileWizard extends ConnectionProfileWizard {

	public TeiidConnectionProfileWizard() {
		super();
		wizardMap.put("HSQLDB", new ConnectionProfileHsqlPage(this, 2));
		wizardMap.put("XML File URL Source", new ConnectionProfileXmlUrlPage(this, 2));
		wizardMap.put("XML Local File Source", new ConnectionProfileXmlLocalPage(this, 2));
	}
}
```