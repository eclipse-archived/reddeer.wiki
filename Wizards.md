## Obsolete page !!!

All wizard dialogs in RedDeer extend *org.jboss.reddeer.eclipse.jface.wizard.WizardDialog* class. It represents the dialog itself, not a concrete wizard page and offers methods like next, finish etc. It does not specify how the dialog is open (you instantiate the dialog once it is open in Eclipse). 

### New Wizard Dialog
Mostly you will extend _org.jboss.reddeer.eclipse.jface.wizard.NewWizardDialog_ which is a special abstract subclass of wizard dialog. It represents wizards accessible by top menu (File -> New -> Other...). It contain logic for opening the wizard. Other examples of such a wizard are
* _org.jboss.reddeer.eclipse.jface.wizard.ImportWizardDialog_
* _org.jboss.reddeer.eclipse.jface.wizard.ExportWizardDialog_

### Pages in Wizard Dialog
Wizard page represents the content of the wizard (text fields, combo boxes, etc.). Every wizard dialog can provide access to the wizard pages. This means that you do not have to find the concrete wizard page to use, it is created by the wizard dialog. To create a wizard page just extend _org.jboss.reddeer.eclipse.jface.wizard.WizardPage_ as follows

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
As you can see the wizard page can exist as standalone unit. So, you can instantiate a wizard page by yourself but you can still use the dialog's methods next, cancel, finish etc. 

For accessing pages from wizard dialog you have to add these pages to the wizard by the method _addWizardPage(WizardPage page, int pageIndex)_. This approach allows you to add wizard pages at runtime. Then, you can get the page by calling _getWizardPage()_ (or by _getFirstPage()_ for the first page).

```java
public class NewJavaClassWizardDialog extends NewWizardDialog {
	
	public NewJavaClassWizardDialog() {
		super("Java", "Class");
		// now, you don't have to override getFirstPage()
		addWizardPage(new NewJavaClassWizardPage(), 1);
	}
	
	@Override
	// this approach allows to get page without type casting
	public NewJavaClassWizardPage getFirstPage() {
		return new NewJavaClassWizardPage();
	}
}
```

### Example
Example of using wizards in Red Deer framework

```java
NewJavaClassWizardDialog javaClassWizardDialog = new NewJavaClassWizardDialog();
javaClassWizardDialog.open();
		
NewJavaClassWizardPage wizardPage = javaClassWizardDialog.getFirstPage();
wizardPage.setName("MyClass");
wizardPage.setPackage("org.reddeer.example");
		
javaClassWizardDialog.finish();
```