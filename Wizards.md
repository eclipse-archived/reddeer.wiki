## Obsolete page !!!

All wizard dialogs in RedDeer extend org.jboss.reddeer.eclipse.jface.wizard.WizardDialog class. It represents the dialog itself, not a concrete wizard page and offers methods like next, finish etc. It does not specify how the dialog is open (you instantiate the dialog once it is open in Eclipse). 

### New Wizard Dialog

Mostly you will extend org.jboss.reddeer.eclipse.jface.wizard.NewWizardDialog which is a special abstract subclass of wizard dialog. It represents wizards accessible by top menu (File -> New -> Other...). It contain logic for opening the wizard. Other examples of such a wizard are
* org.jboss.reddeer.eclipse.jface.wizard.ImportWizardDialog
* org.jboss.reddeer.eclipse.jface.wizard.ExportWizardDialog

### Pages in Wizard Dialog

Every wizard dialog can provide access to the wizard pages. This means that you do not have to find the concrete wizard page to use, it is created by the wizard dialog. To create a wizard page just extend org.jboss.reddeer.eclipse.jface.wizard.WizardPage as follows

```java
public class NewJavaClassWizardPage extends WizardPage {
	
	public void setName(String name){
		new LabeledText("Name:").setText(name);
	}
	
	public void setPackage(String packageName) {
		new LabeledText("Package:").setText(packageName);
	}
	
	public void setStaticMainMethod(boolean setMainMethod) {
		new CheckBox(4).toggle(setMainMethod);
	}
}
```

Sometimes it is not possible to provide all wizard pages by wizard dialog, mainly because they're added by extension point. In that case you have to find and instantiate it by yourself but you can still use the dialog's methods next, cancel, finish etc.

Wizard page represents the content of the wizard (text fields, combo boxes, etc.). 

Example:
<pre><code>
NewJavaClassWizardDialog javaClassWizardDialog = new NewJavaClassWizardDialog();
javaClassWizardDialog.open();
		
NewJavaClassWizardPage wizardPage = javaClassWizardDialog.getFirstPage();
wizardPage.setName("MyClass");
wizardPage.setPackage("org.reddeer.example");
		
javaClassWizardDialog.finish();
</code></pre>