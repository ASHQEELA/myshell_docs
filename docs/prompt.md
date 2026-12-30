# Prompt escapes

`PS1` is the main prompt and `PS2` the continuation prompt. The default prompt shows the folder, adds the git branch in brackets inside a repository, and turns red after a failed command.

| Escape | Meaning |
|---|---|
| <code>\w</code> | Current folder, <code>~</code> for home. |
| <code>\W</code> | Last part of the folder. |
| <code>\u  \h</code> | User name, host name. |
| <code>\$</code> | <code>$</code>, or <code>#</code> for root. |
| <code>\j</code> | Running jobs. |
| <code>\?</code> | Exit status of the last command. |
| <code>\t  \T  \A  \@</code> | Time: 24-hour <code>HH:MM:SS</code>, 12-hour <code>HH:MM:SS</code>, <code>HH:MM</code>, 12-hour with am or pm. |
| <code>\d</code> | Date, like <code>Thu Nov 12</code>. |
| <code>\g</code> | Git branch. Empty outside a repository. A detached head shows seven characters of the commit. |
| <code>\n  \e  \\</code> | Newline, escape character, backslash. |
| <code>\[  \]</code> | Wrap color codes so line editing counts width correctly. |

The branch comes from reading `.git/HEAD`, so git does not need to be installed. Worktrees and submodules work.

### Themes { #prompt-themes }

A theme sets the colors of the default prompt, the syntax colors in the editor and the color of Pip. Every theme except `default` and `mono` also colors the text you type and the text commands print. Run `theme` to see the list with a preview. Run `theme ocean` to switch. The choice is saved in `~/.myshell_theme` and used next time. Press Tab after `theme` to complete a name.

| Theme | Look |
|---|---|
| <code>default</code> | Green folder, red failures. |
| <code>ocean</code> | Blues and cyans. |
| <code>forest</code> | Greens and earth tones. |
| <code>sunset</code> | Warm reds and yellows. |
| <code>light</code> | Darker colors for a white background. |
| <code>mono</code> | No colors at all. |

- `theme reset` goes back to `default`.
- `MYSHELL_THEME=ocean` picks the theme at start and wins over the saved choice.
- A program that sets its own colors, such as `ls --color`, keeps them. Only its plain text takes the theme color.
- A `PS1` you set yourself keeps its own colors. `NO_COLOR` turns colors off in every theme.
- Put `theme forest` in `~/.myshellrc` to choose it in a startup file.
