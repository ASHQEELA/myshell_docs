# Install and run

### Install { #install-install }

```text
uvx myshell-py                run without installing
uv tool install myshell-py    install it
pip install myshell-py
```

!!! note

    The package is `myshell-py`. It installs two commands, `myshell` and `myshell-py`. After `uv tool install` or `pip install`, type `myshell` to start.

### Windows setup { #install-windows-setup }

1. Install Python 3.9 or newer from python.org, or run `winget install Python.Python.3.13`.
2. Install Node.js 20 or newer for the full-screen app: `winget install OpenJS.NodeJS.LTS`. Open a new terminal afterwards.
3. Run `pip install myshell-py`, then `myshell`.

!!! note

    Without Node.js, myshell prints one line saying so and starts the plain prompt. Windows Terminal draws the screen best. Set `MYSHELL_UI=classic` or use `myshell --classic` to always get the plain prompt.

### Other ways to install { #install-other-ways-to-install }

| Way | Command |
|---|---|
| pipx | <code>pipx install myshell-py</code> |
| Scoop (Windows) | <code>scoop install myshell</code> |
| Homebrew | <code>brew install myshell-py</code> |
| Single file | Download <code>myshell-windows.exe</code>, <code>myshell-macos</code> or <code>myshell-linux</code> from the Releases page. No Python needed. |

Each release tag builds the PyPI package, the single files with a `SHA256SUMS.txt` list, and updates the Scoop bucket, the Homebrew tap and the winget manifest. Scoop and Homebrew need the bucket and tap repositories to exist. The files in the `packaging` folder show the setup.

### Run from a clone { #install-run-from-a-clone }

```text
python shell.py                  interactive shell
python shell.py -c "echo hi"     run one command string
python shell.py script.sh a b    run a script. $1 is a, $2 is b
python -m myshell                same thing, as a package
uv run myshell                   uses pyproject.toml
```

With `-c` you can pass a name and arguments: `myshell -c 'echo "$0 $1"' name one` prints `name one`.

### Optional line editor { #install-optional-line-editor }

If `prompt_toolkit` is installed and you are on a real terminal, you get Ctrl+R history search, grey suggestions and syntax colors. Without it the shell uses plain `input()` and readline. Set `MYSHELL_EDITOR=basic` to choose the plain prompt yourself.
