# Full-screen app

![The full-screen app with Files, Commands, Processes and Schedule panels](assets/tui.png)

`myshell` opens this screen when Node.js 20 or newer is installed. It is written in TypeScript with Ink. Python runs your commands and the screen draws them. The colors follow your `theme`.

| Panel | What it shows | Keys |
|---|---|---|
| Commands | Your shell, with scrollback, history and Pip tips | <code>Enter  Tab  Up  Down  Ctrl+C</code> |
| Files | The current folder with icons and sizes | <code>Enter  h  i  e  .</code> |
| Processes | Live CPU and memory, plus background jobs | <code>x  X  s</code> |
| Schedule | Cron and at tasks, with the last output | <code>a  d  r</code> |
| Git | Branch, changed files and the diff | <code>s  a  u  c  P  L</code> |
| Aliases and variables | Aliases, variables and functions | <code>Tab  e  a  d</code> |

| Key | Action |
|---|---|
| <code>Ctrl+K</code> | Search commands, history, files and actions |
| <code>Ctrl+R</code> | Search the history |
| <code>Ctrl+F  Ctrl+P  Ctrl+T</code> | Files, processes, schedule. F2 F3 F4 do the same. |
| <code>Ctrl+B</code> | Git panel |
| <code>Ctrl+O</code> | Aliases and variables |
| <code>Ctrl+G  F1</code> | Help |
| <code>Ctrl+S</code> | Search the output. Enter finds the next match. |
| <code>Ctrl+Y</code> | Copy the last output |
| <code>Ctrl+N</code> | New tab |
| <code>Alt+Left  Alt+Right</code> | Switch tab |
| <code>Alt+W  Alt+N</code> | Wider or narrower tab. You can also drag the right edge of a tab. |
| <code>Ctrl+D</code> | Close the tab when the line is empty |
| <code>Esc</code> | Back to Commands |
| <code>z</code> | Zoom the panel |
| <code>Ctrl+Q</code> | Quit |

### Features { #tui-features }

- **Git panel.**  Press `s` to stage or unstage the file. `c` types `git commit -m "` for you. `P` and `L` type push and pull.
- **Palette.**  `Ctrl+K` finds anything by a few letters: a past command, a file, a command name, or an action such as Pick a theme.
- **Tab list.**  Tab shows all matches in a list. Tab and the arrows walk through it.
- **Mouse.**  Click a panel to focus it, click a file twice to open it, use the wheel to scroll. Hold Shift to select text. The palette action Mouse on or off turns it off.
- **Theme picker.**  Moving through the list previews each theme. Enter keeps it. Esc puts the old one back.
- **Tabs.**  Each tab is its own shell with its own folder and history. A new tab starts in the folder you are in. Hover a tab to see the `⋯` menu: rename, move left or right, close the others, reset widths, split. Drag a tab to reorder it, drag its last column to resize it, or middle click to close it. `Alt+W` and `Alt+N` widen and narrow the open tab.
- **Split view.**  `Alt+S` shows two tabs side by side. Click a pane to pick it. `Alt+Left` and `Alt+Right` swap the panes. A program opens in the pane you are in. Press `Alt+S` again to close the split.
- **Session restore.**  The tabs, folders, widths, names, split and active tab come back on the next start. They live in `~/.myshell/session.json`. Set `MYSHELL_FRESH=1` to start clean once.
- **Header.**  The clock, CPU and memory show at the right, with a small graph of the CPU.
- **Programs.**  Nineteen small programs open in the screen. See [Small programs](programs.md).
- **Pip tips.**  The footer explains pipes, redirects, open quotes and a few commands while you type.

### First start { #tui-first-start }

The first time you open the screen, Pip gives a short tour of what myshell does: the panels, the palette, the small programs and the guide. It shows once. Type `welcome` to see it again. The header shows the time at the right, next to CPU and memory.

### Behavior { #tui-behavior }

- A wide window (132 columns or more) shows four panels. From 96 columns the Files panel hides. Under 96 only Commands shows. The hidden panels open full screen.
- Commands that ask questions, such as `guide` and `read`, work inside the panel. Type your answer and press Enter. Ctrl+D ends the input.
- `edit`, `less`, `man`, `ssh`, `python` and `top` pause the screen and use the real terminal. Start a line with `!` to do the same for any program.
- `x` in Processes asks before it stops anything. `X` force kills.
- `myshell --classic` or `MYSHELL_UI=classic` gives the plain prompt. `myshell --tui` opens the older Python screen.
- To see why a Windows run misbehaves, set `MYSHELL_RPC_LOG` to a file name. The engine writes its requests and errors there.
