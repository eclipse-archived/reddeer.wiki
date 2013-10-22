### Implementation

### Usage
```java
NewJavaClassWizardDialog wizard = new NewJavaClassWizardDialog();
wizard.open();
wizard.getFirstPage().setName("HelloWorld");
wizard.getFirstPage().setPackage("com.example.helloworld");
wizard.finish();
```