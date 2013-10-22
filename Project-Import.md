### API / Abstract
* [WizardDialog](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.jface/src/org/jboss/reddeer/eclipse/jface/wizard/WizardDialog.java) / [TopMenuWizardDialog](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.jface/src/org/jboss/reddeer/eclipse/jface/wizard/TopMenuWizardDialog.java) / [ImportWizardDialog](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.jface/src/org/jboss/reddeer/eclipse/jface/wizard/ImportWizardDialog.java)

### Implementation
* [ExternalProjectImportWizardDialog](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.eclipse/src/org/jboss/reddeer/eclipse/ui/wizards/datatransfer/ExternalProjectImportWizardDialog.java)

### Test Implementation
* [ExternalProjectImportWizardDialogTest](https://github.com/jboss-reddeer/reddeer/blob/master/tests/org.jboss.reddeer.eclipse.test/src/org/jboss/reddeer/eclipse/test/ui/wizards/datatransfer/ExternalProjectImportWizardDialogTest.java)

### Usage
```java
ImportWizardDialog wizard = new ExternalProjectImportWizardDialog();
wizard.open();
wizard.getFirstPage().setRootDirectory("...");
wizard.getFirstPage().selectAllProjects();
wizard.getFirstPage().copyProjectsIntoWorkspace(true);
wizard.finish();
```