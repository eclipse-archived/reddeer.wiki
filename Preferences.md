Preferences API offers functionality to set available Eclipse preferences accessible via Eclipse menu Window > Preferences.

Tests usually consist of these steps:

1. Instantiate RedDeer class implementing required Preferences page
2. Open Preferences dialog with required preferences page displayed calling method open
<code><pre>&lt;preferencesPage&gt;.open()</pre></code>
3. Invoke required methods handling interaction with view
<code><pre>
&lt;preferencesPage&gt;.&lt;method0(...)&gt;
&lt;preferencesPage&gt;.&lt;method1(...)&gt;
&lt;preferencesPage&gt;.&lt;method2(...)&gt;
</pre></code>
4. Close Preferences widow either via methos ok or cancel
<code><pre>
&lt;preferencesPage&gt;.&lt;ok()&gt;
</pre></code>
<code><pre>
&lt;preferencesPage&gt;.&lt;cancel()&gt;
</pre></code>

For more details see documentation of [Runtime Preferences](Runtime-Preferences).