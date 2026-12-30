# Interactive use

### Editing { #interactive-editing }

| Key | Action |
|---|---|
| Tab | Complete a command, function name or path. Press twice for choices. |
| Up / Down | Walk through history. |
| Ctrl+R | Search history backward. Press again for the next match. |
| Right arrow, End | Accept the grey suggestion (needs prompt_toolkit). |
| Ctrl+C | Stop the running command. |
| Ctrl+Z | Pause it. Then <code>bg</code> or <code>fg</code>. |
| Ctrl+D | Leave the shell at an empty prompt. |

With the optional editor, a known command is green, an unknown one is red, strings are yellow and variables are cyan. A red command is often a typo.

### Slow commands { #interactive-slow-commands }

After a command that runs longer than 2 seconds, the shell prints `took 3.2s`. Change the limit with `SLOW_COMMAND_SECS=5`, or turn it off with `SLOW_COMMAND_SECS=off`.

### Startup and history { #interactive-startup-and-history }

- `~/.myshellrc` runs at every interactive start. Put aliases, variables and `PS1` there.
- History is kept in `~/.custom_shell_history`, limited to 1000 entries.
- `trap '...' EXIT` commands run when the shell ends.

```text
# ~/.myshellrc
PS1='\u@\h \W \g \$ '
PS2='more> '
alias ll='ls -l'
SLOW_COMMAND_SECS=5
```
