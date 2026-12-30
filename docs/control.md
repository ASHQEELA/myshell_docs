# Control flow

```text
if [ -f notes.txt ]; then
  echo found
elif [ -d notes ]; then
  echo folder
else
  echo missing
fi

for f in *.txt; do echo "$f"; done
while read line; do echo "$line"; done < /dev/null
until [ $n -ge 3 ]; do n=$((n+1)); done

case $file in
  *.png|*.jpg) echo image ;;
  *.txt)       echo text ;;
  *)           echo other ;;
esac
```

- `break N` and `continue N` leave or skip N loop levels.
- A bare `for x; do ... done` loops over `"$@"`.
- `case` patterns use `*`, `?` and `[a-z]`, joined with `|`. Quoted characters match literally.
- `test` and `[ ]` check files (`-e -f -d -r -w`), strings (`-z -n = !=`) and numbers (`-eq -lt` and friends), with `!`.
