# System tools

These commands make myshell feel like a small operating system. They work on Linux, macOS and Windows.

### Startup file and scripts { #tools-startup-file-and-scripts }

- `~/.myshellrc` runs when the shell starts. Put aliases, `PATH` and `theme` there.
- `myshell --norc` skips it. `myshell --rcfile FILE` or `MYSHELLRC=FILE` reads another file.
- `myshell script.msh a b` runs a file. `$0` is the file name, `$1` is `a`, `$#` is 2. A first line starting with `#!` is ignored.
- A syntax error names the file and the line.

### Processes { #tools-processes }

- `ps` shows your shell and its children. `ps -e` shows everything.
- `top -n 1` prints one frame. `top` alone refreshes every second until Ctrl+C.
- `kill PID` sends SIGTERM. `kill -9 PID` or `kill -KILL PID` forces it. `kill %1` stops job 1. On Windows every signal ends the process.

### Editor { #tools-editor }

`edit notes.txt` opens a full-screen editor. It creates the file when you save. `nano` runs the same editor when your system has none.

| Key | Action |
|---|---|
| <code>^S</code> | Save |
| <code>^X</code> | Exit. With unsaved changes, press it twice to discard. |
| <code>^W  ^N</code> | Find, then find the next match |
| <code>^G</code> | Go to a line |
| <code>^Z  ^Y</code> | Undo and redo |

### Scheduler { #tools-scheduler }

Tasks run in the background while a myshell window is open. Nothing runs while no myshell is open. Output goes to `~/.myshell_cron.log`.

```text
cron add '*/5 * * * *' echo hi     # every 5 minutes
cron add '0 9 * * 1-5' backup.msh  # weekdays at 09:00
cron                               # list tasks with the next run
cron check '30 4 1,15 * *'         # test a schedule
cron log                           # show the output
cron rm 1                          # remove task 1
at 17:30 echo hi                   # once, at 17:30
at +10m echo hi                    # in 10 minutes
at -l                              # list waiting tasks
```

Quote the schedule so the shell does not expand the stars. `MYSHELL_NOCRON=1` turns the background checks off.
