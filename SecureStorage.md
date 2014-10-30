# Secure Storage support

Red Deer supports handling Secure Storage dialogs. Current implementation allow you just to turn on/off the secure storage (it's mostly about disabling a prompt on master password which causes triggering secure storage) but later versions will provide much more convenient way to handle secure storage.

If you want to disable secure storage dialog, use _StoragePreferencePage_ to do it. It requires opening a Workbench preference dialog first to handle storage preferences. To disable secure storage use following chunk of code:

    WorkbenchPreferenceDialog preferenceDialog = new WorkbenchPreferenceDialog();
    StoragePreferencePage storagePage = new StoragePreferencePage();
    preferenceDialog.open();
    preferenceDialog.select(storagePage);
    for (TableItem item: storagePage.getMasterPasswordProviders()) {
        item.setChecked(enabled);
    }
    storagePage.apply();
    preferenceDialog.ok();