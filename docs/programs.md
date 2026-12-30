# Small programs

Nineteen programs open inside the full-screen app. Type the name, or open the palette with `Ctrl+K`. Press `Esc` to close one and `F1` for its keys.

### draw { #programs-draw }

A pixel canvas. Pick a color, paint with the mouse or keys, and save a PNG.

![The draw program](assets/screens/draw.png)

```text
draw [FILE.png]
```

### code { #programs-code }

A code editor with color, line numbers and search. Open a file from the file panel or by name. In a markdown file, `Ctrl+P` shows the rendered text beside the editor.

![The code program](assets/screens/code.png)

```text
code FILE
```

### mail { #programs-mail }

Read and send email over IMAP and SMTP. Set up an account once, then read in two panes.

![The mail program](assets/screens/mail.png)

```text
mail
```

### http { #programs-http }

Send requests and read the answer. Saved requests live in `~/.myshell/http.json`. The command form is `http GET URL`.

![The http program](assets/screens/http.png)

```text
http  or  http GET URL
```

### notes { #programs-notes }

Short notes with tags and search. The command form is `notes add TEXT`.

![The notes program](assets/screens/notes.png)

```text
notes  or  notes add TEXT
```

### json { #programs-json }

Browse a JSON file as a tree. Open and close branches and copy a path.

![The json program](assets/screens/json.png)

```text
json FILE
```

### play { #programs-play }

Two small games: snake and 2048.

![The play program](assets/screens/play.png)

```text
play snake  or  play 2048
```

### calc { #programs-calc }

A calculator with variables and history. `calc 2*(3+4)` prints the answer.

![The calc program](assets/screens/calc.png)

```text
calc  or  calc EXPR
```

### timer { #programs-timer }

A countdown, a stopwatch and a pomodoro timer.

![The timer program](assets/screens/timer.png)

```text
timer
```

### disk { #programs-disk }

See what takes space. Folders and files show biggest first with bars. `Enter` opens a folder, `Backspace` goes up, `s` sorts by size or name, `d` deletes after you confirm, and `y` copies the path. In the plain prompt, `disk PATH -n 30` prints the biggest items.

![The disk program](assets/screens/disk.png)

```text
disk [FOLDER]
```

### git { #programs-git }

Type `git` with no words. Three tabs: Status, Log and Branches. `Space` stages a file, `Right` opens its changes and `Space` stages one hunk. `c` commits, `p` pulls, `P` pushes, `x` discards after a question. Git with words still runs normal git.

![The git program](assets/screens/git.png)

```text
git  or  gitui
```

### tail and watch { #programs-tail }

`tail -f FILE` opens a live viewer with colors for errors and warnings, a filter, pause and scroll. `watch [-n SECONDS] COMMAND` reruns a command, lights up changed lines and changes speed with `+` and `-`. In the plain prompt both work as normal commands.

![The live tail viewer](assets/screens/tail.png)

![The watch viewer](assets/screens/watch.png)

```text
tail -f app.log
watch -n 2 df
```

### hosts { #programs-hosts }

A saved list of servers. It also reads Host entries from `~/.ssh/config`.

```text
hosts add web user@10.0.0.5
hosts connect web
hosts run web uptime
hosts cp web FILE :/tmp/
hosts test web
```

### sim { #programs-sim }

A lite packet tracer. Add PCs, switches and routers with `a`, link them with `l` and press `Enter` on a device to configure it. Routers and switches use Cisco-style commands such as `enable`, `configure terminal`, `interface gi0/0`, `ip address`, `no shutdown`, `ip route`, `vlan` and `show ip route`. `?` lists commands and `Tab` completes. PCs use `ip 10.0.0.2/24 10.0.0.1`, `ipconfig`, `ping` and `tracert`. Press `p` to ping between devices and `e` to step through each packet. `o` opens four example labs with goals. `w` saves. Maps live in `~/.myshell/sim`. `t` lists every frame of the last ping or traceroute and scrolls. `f` exports the map to a file you can share, and `i` imports one.

![The sim program](assets/screens/sim.png)

```text
sim
```

### diffview { #programs-diffview }

Compare two text files side by side, or see what git changed. `diffview A B` (short form `dv`) shows removed lines on the left and added lines on the right, with line numbers. `diffview` alone shows the working tree against HEAD, one file at a time. `diffview --staged` shows staged changes and `diffview main` compares with a revision. `n` and `p` jump between changes, `[` and `]` switch file, `f` folds long unchanged runs and the arrows scroll.

```text
diffview old.txt new.txt
diffview --staged
```

### serve { #programs-serve }

Share a folder over HTTP and watch each request arrive. The default port is 8000, and the next free port is used if it is taken. Only your computer reaches it. `--lan` or the `l` key opens it to your network and shows a warning. Folders show a file list, `index.html` is served when present, and range requests work. Dotfiles stay hidden until you add `--hidden` or press `h`. `c` copies the address, `x` clears the log and `Esc` stops the server.

```text
serve
serve ./site -p 9000
serve --lan
```

### db { #programs-db }

Browse a SQLite file. It opens read-only. Tables show on the left with row counts, rows on the right. `Tab` moves between them, `/` runs SQL, `s` shows the schema, `e` saves CSV and `y` copies a cell. In the plain prompt, `db FILE` lists tables and `db FILE "select ..." --csv out.csv` saves a query.

![The db program](assets/screens/db.png)

```text
db FILE.db
```

### tasks { #programs-tasks }

Lists what the folder can run, from `Makefile`, `package.json`, `justfile` and `pyproject.toml`. `Enter` runs a task and shows the output under the list. `/` filters. In the plain prompt, `tasks NAME` runs and `tasks -n NAME` prints the command.

![The tasks program](assets/screens/tasks.png)

```text
tasks
```

### snip, archives and replace { #programs-snip }

`snip` saves a command under a name. Use `{slot}` for values you give later. `zip`, `unzip` and `tar` fill the gap on systems that lack them, and refuse unsafe names when unpacking. `replace` changes text in many files and only writes with `--apply`.

```text
snip add up "git pull && git push {remote}"
snip up origin
zip out.zip src notes.txt
tar -czf out.tar.gz src
replace oldName newName -g '*.py'
replace oldName newName -g '*.py' --apply
```

The simulator also does DHCP (`ip dhcp pool` on a router, `ip dhcp` on a PC) and access lists (`access-list 100 deny icmp host A host B` with `ip access-group 100 in`). A denied ping shows `U` and `show access-lists` counts the matches. Six labs ship with it, including DHCP and access lists.

![Device icons](assets/screens/sim-icons.png)

![The access list lab](assets/screens/sim-acl.png)

### Process panel { #programs-procs }

Press `Ctrl+P`. The panel shows a CPU and memory graph. `/` filters by name or pid, `s` sorts, `x` stops and `X` force kills after a question.

![The process panel](assets/screens/procs.png)

### docker { #programs-docker }

Type `docker` with no words for a panel of containers and images. `s` starts, `x` stops, `t` restarts, `d` removes after a question and `Enter` shows logs. Docker with words runs the normal command.

![The docker panel](assets/screens/docker.png)

```text
docker
```

### dotenv and update { #programs-dotenv }

`dotenv` lists the keys of a `.env` file and hides secret values until you add `--show`. `load` exports the keys into the shell and `check` compares with `.env.example`. `update` checks PyPI and prints the upgrade command for your install.

```text
dotenv
dotenv check
dotenv load
update
update --run
```

### z and net { #programs-commands }

`z` jumps to folders you used before. `z web` goes to the best folder with "web" in its path, and `z` alone lists the top ones. `net` checks the network: `net ip`, `net dns NAME`, `net ping HOST`, `net port HOST PORT`, `net scan HOST`, `net cert HOST` and `net wait HOST PORT`. `net ping` uses TCP, so it needs no admin rights.

Typing `json`, `play` or `timer` with no screen open them. Inside the screen these names replace system commands of the same name, such as SoX `play`. Use `command play` or the full path to reach those.
