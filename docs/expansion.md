# Parameter and brace expansion

### Parameter expansion { #expansion-parameter-expansion }

| Form | Result |
|---|---|
| <code>${X:-default}</code> | <code>default</code> when X is unset or empty. <code>${X-default}</code> only when unset. |
| <code>${X:=value}</code> | Same, and also assigns it to X. |
| <code>${X:?message}</code> | Stop with a message when X is unset or empty. |
| <code>${X:+alt}</code> | <code>alt</code> when X is set and not empty, otherwise nothing. |
| <code>${#X}</code> | Length of the value. <code>${#}</code> is the argument count. |
| <code>${X%.txt}  ${X%%p}</code> | Remove the shortest or longest matching ending. |
| <code>${X#p}  ${X##p}</code> | Remove the shortest or longest matching start. |
| <code>${X/old/new}</code> | Replace the first match. <code>//</code> replaces all, <code>/#</code> anchors to the start, <code>/%</code> to the end. |
| <code>${X:off:len}</code> | A slice. A negative offset needs a space: <code>${X: -2}</code>. |
| <code>${X^^}  ${X,,}</code> | Upper case, lower case. One symbol changes only the first letter. |

```text
f=report.final.txt
echo ${f%.txt}      # report.final
echo ${f%%.*}       # report
echo ${f##*.}       # txt
echo ${f//./_}      # report_final_txt
```

### Brace expansion { #expansion-brace-expansion }

```text
echo file.{txt,md}     # file.txt file.md
echo {1..5}            # 1 2 3 4 5
echo {a..e}            # a b c d e
echo {01..03}          # 01 02 03
echo {1..10..4}        # 1 5 9
mkdir -p proj/{src,docs,tests}
```

Quoted braces stay literal, and assignments do not expand braces.

### Arrays and process substitution { #expansion-arrays }

```text
a=(x "two words" z)
a+=(w); a[7]=q
echo ${a[1]} ${a[-1]} ${#a[@]} ${!a[@]}
for i in "${a[@]}"; do echo "[$i]"; done

declare -A m=([x]=1)
m[y]=2
echo ${m[y]} ${!m[@]}

diff <(sort a.txt) <(sort b.txt)
```

`"${a[@]}"` gives one word per element. `${a[*]}` joins them. `${a[@]:1:2}` slices and `${a[@]/x/y}` replaces in each element. `declare -p a` prints the array. `<(command)` runs the command to the end and gives its output as a temp file name. The file is removed at exit.
