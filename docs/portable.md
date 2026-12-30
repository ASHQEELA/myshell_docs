# Commands that work everywhere

These are built in so scripts and Pip's lessons behave the same on every system.

| Command | Options |
|---|---|
| <code>ls</code> | <code>-a -l -1 -h -d</code>. One name per line when output is not a terminal. |
| <code>cat</code> | <code>-n</code>. A file name of <code>-</code> or none reads standard input. |
| <code>head</code> | <code>-n N</code>, <code>-nN</code>, <code>-N</code>. Several files get headers. |
| <code>tr</code> | <code>-d -s -c</code>, ranges, classes like <code>[:upper:]</code>, escapes. |
| <code>sleep</code> | Seconds as a decimal, suffixes <code>s m h d</code>, several values add up. |
| <code>mkdir</code> | <code>-p</code>. |
| <code>rm</code> | <code>-r -R -f</code>. Refuses <code>/</code>, a drive root and your home folder. |
| <code>cp  mv</code> | <code>-r -f -n</code> for <code>cp</code>, <code>-f -n</code> for <code>mv</code>. Several sources go into a folder. |
| <code>touch</code> | <code>-c</code>. |
| <code>wc</code> | <code>-l -w -c -m</code>, with a total line for several files. |
| <code>grep</code> | <code>-i -v -n -c -l -q -w -F -E -r -H -h -e</code>. Patterns use Python regular expressions. Status 0 match, 1 none, 2 error. |

!!! tip

    **Which one runs?**  A real program of the same name on your PATH wins, so Linux and macOS keep GNU or BSD tools. The built-in one runs where there is no such program. Set `MYSHELL_PORTABLE=1` to always use the built-in ones. `type ls` shows which you get.

Pipelines that include built-in commands work without fork. On Windows each stage runs after the other and passes its whole output on.
