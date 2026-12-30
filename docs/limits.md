# Limits

A suite of 122 scripts runs through bash and myshell and compares output and exit code. All 122 match. Run it with `python tests/compat/run.py`. Not covered: `select`, coprocesses and many `shopt` options.

- Only file descriptors 0, 1 and 2 are redirected.
- Here-documents do not work inside multi-line `if`, loop and function blocks.
- A pipe or a redirect after `fi`, `done`, `esac` or `}` works. The block runs in a subshell when it is in a pipe, so `cmd | while read x; do n=1; done` does not change `n` in your shell, as in bash. `&` after a block is an error.
- Function bodies must be `{ ...; }` groups. There is no `select`. Arithmetic does not read array elements yet, and `read -a` is missing.
- `test` has no `-a`, `-o` or parentheses.
- On Windows there is no job control. `&` runs in the foreground, and `fg`, `bg` and `wait` are unavailable.
- Signal traps run at the next command boundary, not in the middle of a command.
