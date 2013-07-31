## API / Abstract
* [WizardDialog](https://github.com/jboss-reddeer/reddeer/blob/master/org.jboss.reddeer.jface/src/org/jboss/reddeer/eclipse/jface/wizard/WizardDialog.java) / [TopMenuWizardDialog](https://github.com/jboss-reddeer/reddeer/blob/master/org.jboss.reddeer.jface/src/org/jboss/reddeer/eclipse/jface/wizard/TopMenuWizardDialog.java)

## Implementation
* [ImportWizardDialog](https://github.com/jboss-reddeer/reddeer/blob/master/org.jboss.reddeer.jface/src/org/jboss/reddeer/eclipse/jface/wizard/ImportWizardDialog.java)
* [ExportWizardDialog](https://github.com/jboss-reddeer/reddeer/blob/master/org.jboss.reddeer.jface/src/org/jboss/reddeer/eclipse/jface/wizard/ExportWizardDialog.java)

## Test Implementation
* [TestingImportWizard](https://github.com/jboss-reddeer/reddeer/blob/master/org.jboss.reddeer.jface.test/src/org/jboss/reddeer/jface/test/wizard/ImportWizardDialogTest.java)
* [TestingExportWizard](https://github.com/jboss-reddeer/reddeer/blob/master/org.jboss.reddeer.jface.test/src/org/jboss/reddeer/jface/test/wizard/TestingExportWizard.java)

## Usage
**Instantiate Package Explorer**
```java
PackageExplorer packageExplorer = new PackageExplorer();
```

**Open Package Explorer**
```java
packageExplorer.open();
```

**Select project within Package Explorer**
```java
packageExplorer.selectProject("testProject");
```

**Get all projects contained in Package Explorer**
```java
packageExplorer.getProjects();
```

**Check if project is displayed within Package Explorer**
```java
boolean containsProject = packageExplorer.containsProject("testProject");
```