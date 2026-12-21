# HTB — PINsmith

## Challenge Information

- Category: Coding / Miscellaneous
- Difficulty: Easy
- Target: 154.57.x.x:xxxxx

## Scenario

CygnusCorp protects an internal system with a numeric PIN. Some digits are known, while the remaining positions are represented by asterisks.

The task is to generate every valid PIN matching the pattern. No two adjacent digits may be equal, and every result must be printed on a separate line in lexicographical order.

## Initial reconnaissance

The target exposes a web-based coding interface. I checked the root page:

~~~bash
curl -i http://154.57.x.x:xxxxx/
~~~

The response showed a coding challenge interface. I saved the page and searched for the code execution endpoint:

~~~bash
curl -s http://154.57.x.x:xxxxx/ -o pinsmith.html
rg -ni 'fetch|run|code|language|challenge|input|pin' pinsmith.html
~~~

The JavaScript showed that submitted code is sent to /run as JSON:

~~~javascript
fetch("/run", {
    method: "POST",
    headers: {
        "Content-Type": "application/json",
    },
    body: JSON.stringify({
        code: code,
        language: "python",
    }),
})
~~~

## Input and output rules

The page description specifies:

- Known digits are fixed.
- Unknown positions are represented by *.
- Adjacent digits cannot be equal.
- Every valid PIN must be printed on its own line.
- Output must be lexicographically sorted.

For example, the pattern *23 produces:

~~~text
023
123
323
423
523
623
723
823
923
~~~

The value 223 is excluded because the first two digits would be equal.

## Solver approach

I used recursive backtracking:

1. Read the PIN pattern.
2. Process it from left to right.
3. For a known digit, only use that digit.
4. For *, try digits 0 through 9.
5. Reject a digit if it equals the previous digit.
6. Store complete PINs.

Since digits are tried in ascending order, the output is already lexicographically sorted.

## Formatting mistake

My first submission used a string containing a literal backslash followed by n instead of a real newline. The service returned the correct expected PINs, but rejected the output because all results were effectively on one line.

The correct statement is:

~~~python
print("\n".join(out))
~~~

This prints a real newline between each generated PIN.

## Final solver

~~~python
s = input().strip()
out = []

def generate(index, current):
    if index == len(s):
        out.append("".join(current))
        return

    choices = s[index] if s[index] != "*" else "0123456789"

    for digit in choices:
        if index > 0 and digit == current[-1]:
            continue

        current.append(digit)
        generate(index + 1, current)
        current.pop()

generate(0, [])
print("\n".join(out))
~~~

## Submitting the solution

The code can be submitted to the execution endpoint with:

~~~bash
curl -X POST http://154.57.x.x:xxxxx/run \
  -H 'Content-Type: application/json' \
  -d @payload.json
~~~

The server executed the solver against its hidden test cases. After fixing the newline formatting, it returned:

~~~json
{
  "challengeCompleted": true,
  "flag": "HTB{3ff1c13nt_P1n_Cr4cK1nG}"
}
~~~

## Flag

~~~text
HTB{3ff1c13nt_P1n_Cr4cK1nG}
~~~

## Lessons learned

- Recursive backtracking is a simple way to enumerate constrained combinations.
- Trying digits in ascending order produces lexicographical output naturally.
- Automated coding challenges are strict about output formatting.
- A literal backslash-n is not the same as an actual newline.
