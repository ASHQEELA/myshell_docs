# Redirection

| Syntax | Effect |
|---|---|
| <code>&gt; file  &gt;&gt; file</code> | Write or append standard output. |
| <code>&lt; file</code> | Read standard input from a file. |
| <code>2&gt; file  2&gt;&gt; file</code> | Write or append standard error. |
| <code>&amp;&gt; file  &amp;&gt;&gt; file</code> | Both output and error. |
| <code>2&gt;&amp;1  1&gt;&amp;2</code> | Join one stream to the other. Applied left to right. |
| <code>&lt;&lt;&lt; 'text'</code> | A here-string. |
| <code>&lt;&lt;EOF</code> | A here-document. <code>&lt;&lt;-EOF</code> strips leading tabs. <code>&lt;&lt;'EOF'</code> turns expansion off. |

Only file descriptors 0, 1 and 2 are redirected.
