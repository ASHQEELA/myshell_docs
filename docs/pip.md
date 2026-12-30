# Pip, the guide

Pip is a small character who lives in the shell. Pip greets you at startup with a tip (real terminals only). On the very first start Pip shows a longer welcome and explains mistakes: a mistyped command gets *Did you mean ...?*, and an unclosed quote, `$(` or block gets a plain explanation.

| Command | What it does |
|---|---|
| <code>guide</code> | Menu of 13 lessons. <code>[x]</code> marks the ones you finished. |
| <code>guide TOPIC</code> | Jump to a lesson by name or number: <code>guide pipes</code>, <code>guide 2</code>. |
| <code>guide quiz [TOPIC] [N]</code> | N multiple-choice questions, default 5, from 42. Answer with a letter or number. <code>q</code> stops. |
| <code>guide progress</code> | Finished lessons and best quiz scores. <code>guide progress reset</code> clears them. |
| <code>guide cheat  guide tip  guide list</code> | Cheat sheet, one tip, topic list. |
| <code>guide off</code> | Hide Pip for this session. Put <code>GUIDE=off</code> in <code>~/.myshellrc</code> to hide Pip always. |

### Lessons { #pip-lessons }

In a lesson, each step shows a command. Press Enter to run it, `s` to skip, `q` to stop. Finishing a lesson records it in `~/.myshell_progress.json`. Scripts, `-c` and piped input never show Pip.
