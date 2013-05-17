Views API offers simple way how to use all functionality offered by particular view.

Tests usually consist of these steps:

1. Instantiate RedDeer class implementing tested view
2. Open tested view via method open
<pre><code>&lt;view&gt;.open()</code></pre>
3. Invoke required methods handling interaction with view
<pre><code>&lt;view&gt;.&lt;method0(...)&gt;
&lt;view&gt;.&lt;method1(...)&gt;
&lt;view&gt;.&lt;method2(...)&gt;
</code></pre>

For more details see documentation of [Package Explorer](Package-Explorer) view.