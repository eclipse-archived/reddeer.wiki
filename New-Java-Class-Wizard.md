### API / Abstract
* [WizardDialog](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.jface/src/org/jboss/reddeer/eclipse/jface/wizard/WizardDialog.java) / [TopMenuWizardDialog](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.jface/src/org/jboss/reddeer/eclipse/jface/wizard/TopMenuWizardDialog.java)

### Implementation
* [NewJavaClassWizardDialog](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.eclipse/src/org/jboss/reddeer/eclipse/jdt/ui/NewJavaClassWizardDialog.java)

### Usage
```java
NewJavaClassWizardDialog wizard = new NewJavaClassWizardDialog();
wizard.open();
wizard.getFirstPage().setName("HelloWorld");
wizard.getFirstPage().setPackage("com.example.helloworld");
wizard.finish();
```