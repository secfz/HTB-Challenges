# HTB — Not Posixtive

## Challenge Information

- Category: Miscellaneous / Scripting
- Difficulty: Easy
- Target: `154.57.x.x:xxxxx`
- Archive password: `hackthebox`

## Scenario

Luigi believes that nobody will understand the secret hidden in his scripting challenge. The service exposes a menu where we can define a mode, choose a binary, provide arguments, and try to beat the competitor.

The important part of the challenge is the custom win condition in the provided Python source.

## Extracting the source

First, I checked the archive contents:

```bash
unzip -l a12c73a5-9cec-45f2-955b-1aa32860d24e.zip
```

The archive contained:

```text
misc_not_posixtive/server.py
```

The archive password was `hackthebox`, so I printed the source directly:

```bash
unzip -P hackthebox -p a12c73a5-9cec-45f2-955b-1aa32860d24e.zip \
  misc_not_posixtive/server.py
```

`unzip -p` prints the selected file to stdout without extracting it to disk.

## Source code analysis

The service accepts a mode, binary, two arguments, and two switches. It then executes the same binary twice:

```python
def execute(bin: str, switch: str, compl: str, mode=0) -> int:
    result = subprocess.run(
        [bin, switch, compl],
        capture_output=True,
        text=True,
        timeout=2
    )
    return result.returncode * mode, partial_output
```

The win condition is:

```python
if (
    debug[0] != debug[1]
    and str(debug[0]) != str(debug[1])
    and hash(debug[0]) == hash(debug[1])
    and isinstance(debug[0], type(debug[1]))
):
    print(open('flag.txt').read())
```

The two values must be different, have different string representations, have the same hash, and have the same type.

Python has a useful integer hash collision:

```python
hash(-1) == hash(-2)
```

Although the values are different, both are integers and their hashes are equal.

## Controlling the mode

The mode is evaluated with:

```python
evaluated = eval(s)
```

The input is limited to two characters, but `~0` fits and evaluates to `-1`:

```python
eval("~0") == -1
```

## Choosing the executable

The same binary must return two different exit codes for two different arguments. `sed` works:

```bash
sed false false
echo $?
```

This returns exit code `1`.

```bash
sed x x
echo $?
```

This returns exit code `2`.

With mode `-1`, the values become:

```text
1 * -1 = -1
2 * -1 = -2
```

These satisfy every condition:

```python
-1 != -2
str(-1) != str(-2)
type(-1) == type(-2)
hash(-1) == hash(-2)
```

## Connecting to the service

```bash
nc 154.57.x.x:xxxxx
```

The menu is:

```text
1. Create your mode
2. Add it to the bin
3. Research your arguments
4. Let go of your beliefs
5. ! Beat the competitor !
```

## Exploit input

I entered:

```text
1
~0
2
sed
3
false,x
4
false,x
5
```

The input maps to the application as follows:

| Menu option | Input | Result |
|---:|---|---|
| `1` | `~0` | Sets mode to `-1` |
| `2` | `sed` | Selects the executable |
| `3` | `false,x` | Sets the two command arguments |
| `4` | `false,x` | Sets the two switches |
| `5` | — | Runs the win-condition check |

The service executes:

```text
sed false false
sed x x
```

The return codes are `1` and `2`. Multiplying them by `-1` gives `-1` and `-2`, which produce the required hash collision.

## Result

The service printed:

```text
What an awesome player! You have beaten the competitor, you deserve this:
HTB{ret_n3gativ3s_Ar3_b4d_P0SIX_kn3w!}
```

## Flag

```text
HTB{ret_n3gativ3s_Ar3_b4d_P0SIX_kn3w!}
```

## Lessons learned

- Never use `eval()` on user-controlled input.
- Exit codes can be useful when a program compares derived values.
- Python integer hashes can collide for distinct integers.
- Allowing arbitrary system binaries creates an additional attack surface. 
