# Commands and operators

A line holds one or more commands. Operators join them.

| Syntax | Meaning |
|---|---|
| <code>a &#124; b</code> | Send the output of <code>a</code> into <code>b</code>. |
| <code>a; b</code> | Run <code>a</code>, then <code>b</code>. |
| <code>a &amp;&amp; b</code> | Run <code>b</code> only if <code>a</code> succeeded (status 0). |
| <code>a &#124;&#124; b</code> | Run <code>b</code> only if <code>a</code> failed. |
| <code>a &amp;</code> | Run <code>a</code> in the background. Not available on Windows. |
| <code># text</code> | A comment, when <code>#</code> starts a word. |
| <code>{ a; b; }</code> | A group. Runs in the current shell, so <code>cd</code> and variables persist. |

Blocks work on one line or across several. At the prompt the shell asks for more lines (prompt `PS2`) until the block is closed.
