# Quoting and variables

| Form | Effect |
|---|---|
| <code>'text'</code> | Every character stays as typed. |
| <code>"text $X"</code> | Variables and <code>$(...)</code> expand. Spaces stay together. |
| <code>\x</code> | A backslash escapes the next character. |
| <code>NAME=value</code> | Set a variable. |
| <code>NAME=value cmd</code> | Set a variable for one command only. |
| <code>export NAME=value</code> | Set a variable and pass it to programs. |
| <code>$? $$</code> | Last exit status, shell process ID. |
| <code>$0 $1 ... $# $@ $*</code> | Script name, arguments, argument count, all arguments. |
| <code>$(cmd)  `cmd`</code> | Command substitution: the output of <code>cmd</code>. |
| <code>$((1 + 2 * x))</code> | Arithmetic, including <code>+=</code>, <code>?:</code>, hex and octal. |
| <code>* ? [ab] ~</code> | Wildcards and home folder. |

`"$@"` inside double quotes becomes one word per argument, with spaces kept. Without quotes, the shell splits values at spaces.
