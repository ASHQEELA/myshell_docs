# Builtin reference

| Builtin | What it does |
|---|---|
| <code>cd [dir]  cd -</code> | Change folder. <code>-</code> returns to the last one. |
| <code>pwd</code> | Print the current folder. |
| <code>echo [-neE]</code> | Print arguments. <code>-n</code> no newline, <code>-e</code> enables escapes. |
| <code>printf [-v var] fmt args</code> | Format text: <code>%s %d %i %o %x %X %e %f %g %c %b %q %%</code>, widths, precision, <code>*</code>. The format repeats for extra arguments. |
| <code>read [-r] [-p text] [-d c] [-n N] [names]</code> | Read a line into variables. Default name is <code>REPLY</code>. Uses <code>IFS</code> to split. |
| <code>set [-eux] [+eux] [-o name] [-- args]</code> | Options and positional parameters. <code>set</code> alone lists variables. |
| <code>env [-i] [-u N] [A=1] [cmd]</code> | Show the environment, or run a command with changes. |
| <code>which [-a] name</code> | Say how a name runs: alias, function, builtin or program path. |
| <code>theme [NAME&#124;reset]</code> | List the color themes, switch to one and remember it, or go back to the default. |
| <code>tui</code> | Open the full-screen app. Also <code>myshell --tui</code>. |
| <code>ps [-e]</code> | List your shell's processes, or every process with <code>-e</code>. Works on Windows too. |
| <code>top [-n N] [-d SEC] [-s cpu&#124;mem&#124;pid]</code> | A live process list. Ctrl+C stops it. |
| <code>kill [-SIGNAL] PID&#124;%JOB</code> | Stop a process or a job. <code>kill -l</code> lists signals. |
| <code>edit FILE</code> | A small text editor. <code>^S</code> saves, <code>^X</code> exits, <code>^W</code> finds. |
| <code>cron  at</code> | Scheduled tasks. See System tools. |
| <code>type name</code> | Describe a name. |
| <code>alias  unalias [-a]</code> | Define or remove aliases. |
| <code>export  unset [-f&#124;-v]</code> | Environment and variable removal. |
| <code>source file [args]  .</code> | Run a file in this shell. |
| <code>exec cmd</code> | Replace the shell with a command. |
| <code>trap 'cmd' SIG...  trap - SIG  trap -l</code> | Run a command on <code>EXIT</code>, <code>INT</code>, <code>TERM</code>, <code>HUP</code>, <code>USR1</code> or <code>USR2</code>. |
| <code>shift  local  return</code> | Function helpers. |
| <code>true  false  :</code> | Status 0, status 1, status 0. |
| <code>jobs  fg  bg  wait</code> | Job control. Not available on Windows. |
| <code>history [N] [-c] [-d N] [-w f] [-r f]</code> | Show, clear, delete, write or read history. |
| <code>exit [N]</code> | Leave the shell. |
| <code>guide</code> | Pip: lessons, cheat sheet, tips, quiz and progress. |

### Shell options { #builtins-shell-options }

| Option | Effect |
|---|---|
| <code>set -e</code> | Stop at the first failed command. Tests in <code>if</code> and <code>while</code>, and commands before <code>&amp;&amp;</code> or <code>&#124;&#124;</code>, are exempt. |
| <code>set -u</code> | Treat an unset variable as an error. |
| <code>set -x</code> | Print each command to standard error as <code>+ cmd</code>. |

In a script, an expansion error from `${X:?}` or `set -u` ends the script. At the prompt it reports the error and carries on.
