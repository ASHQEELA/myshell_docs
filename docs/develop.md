# Develop and release

### Tests { #develop-tests }

```text
pip install -e ".[dev]"
python -m pytest
python -m pyflakes myshell tests
# or
uv run --extra dev pytest
```

GitHub Actions (`.github/workflows/ci.yml`) runs pytest on Ubuntu, macOS and Windows with Python 3.9 and 3.13, runs pyflakes on Ubuntu, and builds the package with `uv build`.

### Release { #develop-release }

```text
uv build      # dist/*.whl and dist/*.tar.gz
uv publish    # needs a PyPI token or trusted publishing
```

Pushing a tag such as `v0.29.0` runs three workflows: `release.yml` publishes to PyPI with trusted publishing, `executables.yml` builds the single files, and `packages.yml` updates the Scoop bucket, the Homebrew tap and the winget manifest (it needs a `PACKAGES_TOKEN` secret). First add the repository as a trusted publisher on pypi.org (owner `ASHQEELA`, repository `myshell`, project `myshell-py`, workflow `release.yml`, environment `pypi`). Bump `version` in `pyproject.toml` before each release. The command stays `myshell`.

### Environment variables { #develop-environment-variables }

| Variable | Effect |
|---|---|
| <code>MYSHELL_EDITOR</code> | <code>basic</code> uses the plain prompt. <code>fancy</code> forces the prompt_toolkit editor. |
| <code>MYSHELL_PORTABLE</code> | <code>1</code> always uses the built-in ls, cat and the rest. |
| <code>SLOW_COMMAND_SECS</code> | Seconds before <code>took ...</code> is shown. <code>off</code> or <code>0</code> disables it. |
| <code>GUIDE</code> | <code>off</code> hides Pip. |
| <code>MYSHELL_THEME</code> | Theme name to use at start. Wins over the saved choice. |
| <code>MYSHELL_FRESH</code> | <code>1</code> ignores the saved tabs for this start. |
| <code>MYSHELL_HOME</code> | Folder for the session file and other state. Default <code>~/.myshell</code>. |
| <code>NO_COLOR</code> | Any value turns colors off. |
