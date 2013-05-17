Views API offers simple way how to use all functionality offered by particular view.

Tests usually consist of these steps:

1. Instantiate RedDeer class implementing tested view
2. Open tested view via method open <code><pre>&lt;view&gt;.open()</pre></code>
3. Invoke required methods handling interaction with view
<code><pre>
&lt;view&gt;.&lt;method0(...)&gt;
&lt;view&gt;.&lt;method1(...)&gt;
&lt;view&gt;.&lt;method2(...)&gt;
</pre></code>

For more details see documentation of [Package Explorer](Package-Explorer) view.