Preferences API offers functionality to set available Eclipse preferences accessible via Eclipse menu Window > Preferences.

Tests usually consist of these steps:

1. Instantiate RedDeer class implementing required Preferences page
2. Open Preferences dialog with required preferences page displayed calling method open
<pre><code>&lt;preferencesPage&gt;.open()</code></pre>
3. Invoke required methods handling interaction with view
<pre><code>&lt;preferencesPage&gt;.&lt;method0(...)&gt;
&lt;preferencesPage&gt;.&lt;method1(...)&gt;
&lt;preferencesPage&gt;.&lt;method2(...)&gt;
</code></pre>
4. Close Preferences dialog widow either applying changes or discarding them via method ok or cancel
<pre><code>&lt;preferencesPage&gt;.ok()
or
&lt;preferencesPage&gt;.cancel()</code></pre>

For more details see documentation of [Runtime Preferences](Runtime-Preferences).