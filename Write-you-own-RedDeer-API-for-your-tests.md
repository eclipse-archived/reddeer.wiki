Once you start using RedDeer in your tests you find out that would be good to create similar level of abstraction also for your own tested UI Parts. Starting with that is simple and it usually contains just few steps:

* create new eclipse plugin for your eclipse API
* write new View, Editor or Shell Implementation by extending appropriate RedDeer implementations or abstract classes.
* set exports and all needed things in you MANIFEST.MF
* start using your API in your test plugin along with RedDeer API
* if this API covers some specific Eclipse features that are not covered by RedDeer you can also create an issue and provide you code as a pull request to be part of next version of RedDeer.

Here I show you hypothetical example for your API that consists of Login Shell of your product
```java
package com.myeclipseproduct.reddeer.usermodule;
import ...

// Your own RedDeer API implementation
public class LoginShell extends AbstractShell


String username;
String password;

public LoginShell() {
  Shell s = new DefaultShell("Credentials");
}
public setUserName(String username) {
  Text u = new DefaultText("Username:");
  u.setText(username);
}

public setPassword(String password) {
  Text p = new DefaultText("Password");
  u.setText(username);
}

public void login() {
  Button b = new PushButton("Login");
  b.click();
  waitWhile(ShellIsActive(getText());
}
```

Here is how you can use it in your tests let's say com.myeclipseproduct.redder.usermodule.test
```java
@Test
public testMyLoginShell();
  Shell s = new WorkbenchShell();
  Menu m = new ShellMenu("MyEclipseProduct","Login to My Eclipse product");
  m.select();

  // Your own RedDeer API usage
  LoginShell s = new LoginShell();
  s.setUsername("tester");
  s.setPassword("secret");
  s.login();
}
```
You can add some assertion and other code that check the condition but essentially this would test your code and provide re-usability for you test and also for other test components that would need to work with this Login Shell. 