### API / Abstract
* [WizardDialog](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.jface/src/org/jboss/reddeer/eclipse/jface/wizard/WizardDialog.java) / [TopMenuWizardDialog](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.jface/src/org/jboss/reddeer/eclipse/jface/wizard/TopMenuWizardDialog.java)

### Implementation
* [NewFileCreationWizardDialog](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.eclipse/src/org/jboss/reddeer/eclipse/ui/ide/NewFileCreationWizardDialog.java)

### Usage
```java
NewFileCreationWizardDialog wizard = new NewFileCreationWizardDialog();
wizard.open();
wizard.getFirstPage().setFileName("HelloWorld");
wizard.finish();
```