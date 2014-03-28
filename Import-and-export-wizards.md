## API / Abstract
* [WizardDialog](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.jface/src/org/jboss/reddeer/eclipse/jface/wizard/WizardDialog.java) / [TopMenuWizardDialog](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.jface/src/org/jboss/reddeer/eclipse/jface/wizard/TopMenuWizardDialog.java)

## Implementation
* [ImportWizardDialog](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.jface/src/org/jboss/reddeer/eclipse/jface/wizard/ImportWizardDialog.java)
* [ExportWizardDialog](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.jface/src/org/jboss/reddeer/eclipse/jface/wizard/ExportWizardDialog.java)

## Test Implementation
* [ImportWizardDialogTest](https://github.com/jboss-reddeer/reddeer/blob/master/tests/org.jboss.reddeer.jface.test/src/org/jboss/reddeer/jface/test/wizard/ImportWizardDialogTest.java)
* [ExportWizardDialogTest](https://github.com/jboss-reddeer/reddeer/blob/master/tests/org.jboss.reddeer.jface.test/src/org/jboss/reddeer/jface/test/wizard/ExportWizardDialogTest.java)

## Usage
**Implement Export\Import Wizard Dialog**
```java
public class ExportWizardDialogImpl extends ExportWizardDialog {
  public ExportWizardDialogImpl() {
    super(<category>, <name>);
  }
  @Override
  public WizardPage getFirstPage() {
    return <wizard page>;
  }
}
```

**Open Export\Import Wizard**
```java
ExportWizardDialogImpl exportWizardDialogImpl = new ExportWizardDialogImpl();
exportWizardDialogImpl.open();
```

**Move to next page**
```java
exportWizardDialogImpl.next();
```

**Select page**
```java
exportWizardDialogImpl.selectPage(pageIndex);
```

**Finish Wizard**
```java
exportWizardDialogImpl.finish();
```