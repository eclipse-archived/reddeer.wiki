## API / Abstract
* [WizardDialog](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.jface/src/org/jboss/reddeer/eclipse/jface/wizard/WizardDialog.java) / [TopMenuWizardDialog](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.jface/src/org/jboss/reddeer/eclipse/jface/wizard/TopMenuWizardDialog.java)

## Implementation
* [NewWizardDialog](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.jface/src/org/jboss/reddeer/eclipse/jface/wizard/NewWizardDialog.java)

## Test Implementation
* [NewWizardDialogTest](https://github.com/jboss-reddeer/reddeer/blob/master/tests/org.jboss.reddeer.jface.test/src/org/jboss/reddeer/jface/test/wizard/NewWizardDialogTest.java)

## Usage
**Implement New Wizard Dialog**
```java
private class NewWizardDialogImpl extends NewWizardDialog {
  public NewWizardDialogImpl() {
    super(<category>, <name>);
  }
  @Override
  public WizardPage getFirstPage() {
    return <wizard page>;
   }
}
```

**Open New Wizard**
```java
NewWizardDialogImpl newWizardDialogImpl = new NewWizardDialogImpl();
newWizardDialogImpl.open();
```

**Move to next page**
```java
newWizardDialogImpl.next();
```

**Select page**
```java
newWizardDialogImpl.selectPage(pageIndex);
```

**Finish Wizard**
```java
newWizardDialogImpl.finish();
```