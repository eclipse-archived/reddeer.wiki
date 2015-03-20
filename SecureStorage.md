# Secure Storage support

Red Deer supports handling Secure Storage dialogs. Current implementation allows you just to turn on/off the secure storage (it's mostly about disabling a prompt on master password which causes triggering secure storage) but later versions will provide much more convenient way to handle secure storage, handling passwords etc.


To disable secure storage, use following chunk of code:
```java
    WorkbenchPreferenceDialog preferenceDialog = 
      new WorkbenchPreferenceDialog();
    StoragePreferencePage storagePage = new StoragePreferencePage();

    preferenceDialog.open();

    preferenceDialog.select(storagePage);
    for (TableItem item: storagePage.getMasterPasswordProviders()) {
        item.setChecked(enabled);
    }

    storagePage.apply();
    preferenceDialog.ok();
```