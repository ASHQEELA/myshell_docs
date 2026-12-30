# How it works

Each line goes through the same stages.

```mermaid
flowchart LR
  A[Input line] --> B[lexer.py<br/>tokens]
  B --> C[parser.py<br/>tree]
  C --> D[expand.py<br/>words]
  D --> E{executor.py}
  E -->|builtin or function| F[run in the shell]
  E -->|program| G[fork and pipe<br/>or subprocess]
```

| File | Job |
|---|---|
| <code>cli.py</code> | Entry point, interactive loop, traps at exit. |
| <code>lexer.py</code> | Text to tokens. Keeps <code>$(...)</code> and <code>${...}</code> whole. |
| <code>parser.py</code> | Tokens to a tree: pipelines, <code>if</code>, loops, <code>case</code>, groups, functions. |
| <code>expand.py</code> | Variables, parameter and brace expansion, substitution, math, globbing. |
| <code>arith.py</code> | The <code>$((...))</code> evaluator. |
| <code>heredoc.py</code> | Here-document bodies. |
| <code>executor.py</code> | Runs the tree. Fork and pipes on Unix, subprocess on Windows. |
| <code>jobs.py</code> | Process groups and job control. |
| <code>builtins.py  more_builtins.py</code> | Builtin commands and their lookup. |
| <code>coreutils.py</code> | ls, cat, head, tr and the other portable commands. |
| <code>completion.py  editor.py  highlight.py</code> | Tab completion and the optional prompt_toolkit editor. |
| <code>prompt.py</code> | Prompt escapes, git branch, slow-command notice. |
| <code>theme.py</code> | Color themes for the prompt, the editor and Pip. |
| <code>procs.py  textedit.py  sched.py</code> | ps, top, kill, the editor, cron and at. |
| <code>tui.py  tui_theme.py</code> | The older Python full-screen app. |
| <code>rpc.py  launcher.py</code> | The engine behind the Ink screen, and the code that starts it. |
| <code>gitinfo.py  sysstats.py  plugins.py</code> | Git facts, CPU and memory, plugin loading. |
| <code>ui/src</code> | The TypeScript screen, built into <code>myshell/ui/myshell-ui.mjs</code>. |
| <code>guide.py  quiz.py  progress.py</code> | Pip. |
| <code>state.py  compat.py</code> | Shell state, platform checks. |

### Two execution paths { #architecture-two-execution-paths }

On Linux and macOS the executor forks, connects pipes and manages process groups. Without fork (Windows) it uses `subprocess`. A pipeline with built-in commands there runs in memory, one stage after another. `$(...)` runs in the same process with output sent to a temporary file, then restores the folder and variables.
