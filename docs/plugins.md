# Plugins

A plugin is a Python file in `~/.myshell/plugins`. It adds commands and aliases. Plugins run with your rights, so keep only files you trust there.

```text
plugin new hello       make a template
plugin reload          load the files again
plugin list            show what is loaded
plugin dir             print the folder
```

A plugin defines `register(api)`:

```text
def register(api):
    @api.command("hello")
    def hello(state, args, stdout, stderr):
        print("hello", *args, file=stdout)
        return 0
    api.alias("hi", "hello there")
```

- The function gets the shell state, the arguments and the output streams. Its return value is the exit status.
- A plugin with an error prints one line and the others still load.
- `MYSHELL_NOPLUGINS=1` skips all plugins. `MYSHELL_PLUGINS=DIR` reads another folder.
