# Functions

```text
greet() {
  local who=${1:-world}
  echo "hello $who"
  return 0
}
greet Ada
function total { echo $(( $1 + $2 )); }
total 4 5
```

| Item | Meaning |
|---|---|
| <code>$1 $2 ...</code> | Arguments. They are restored when the function ends. |
| <code>$#  $@  "$@"</code> | Count, all arguments, all arguments as separate words. |
| <code>return N</code> | Leave the function with status N. Without N, the last status. |
| <code>local X=v</code> | A variable that lives until the function ends. |
| <code>shift [N]</code> | Drop the first N arguments. |
| <code>unset -f name</code> | Remove a function. |

A function overrides a builtin or program of the same name. Functions can call themselves, up to 200 levels. Redirects on a call apply to everything the function runs: `greet Ada > out.txt`.
