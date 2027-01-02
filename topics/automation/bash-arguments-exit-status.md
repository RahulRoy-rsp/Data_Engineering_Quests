# How do Bash variables, quoting, streams, and exit codes work safely?

## Interview-ready answer

Bash variables hold text, and quoting controls how that text becomes command arguments. Standard output carries normal results, standard error carries diagnostics, and an exit code reports success or failure: conventionally zero means success. For example, `printf '%s\n' "$file"` prints a filename containing spaces as one argument. Quote expansions and check commands explicitly; quoting does not prevent a program from interpreting an argument beginning with `-` as an option, and automated retries or `set -e` do not replace deliberate error handling.

## Detailed explanation

A **shell** reads commands and starts programs. An **argument** is one value passed to a command. A variable is assigned without spaces around `=`; `"$name"` expands its value while preserving it as one argument. Single quotes preserve literal text; double quotes allow expansions such as `$name` while preventing word splitting and filename expansion on that result.

```bash
#!/usr/bin/env bash
input='daily orders.csv'
output='report.txt'

if [[ ! -f "$input" ]]; then
  printf 'Input not found: %s\n' "$input" >&2
  exit 1
fi

if wc -l < "$input" > "$output"; then
  printf 'Wrote report: %s\n' "$output"
else
  rc=$?
  printf 'Count failed (exit %s)\n' "$rc" >&2
  exit "$rc"
fi
```

If `daily orders.csv` contains three newline-terminated lines, `wc` writes a count of 3 to `report.txt`; the confirmation goes to standard output. A missing input prints a diagnostic to standard error and exits 1. `>` redirects standard output, `>&2` sends output to standard error, and `<` reads a named file. Capture `$?` immediately: later commands overwrite it. Redirection avoids having a filename interpreted as an option here. `wc -l` counts newline characters, so an unterminated final line is a caveat.

To pass a variable number of arguments, use an array and expand `"${args[@]}"`, which preserves each element as a separate argument; forward positional arguments with `"$@"`. Avoid constructing a command string for `eval`, which turns data into shell code. Where supported, `--` terminates options before an untrusted filename; not every command implements it. Do not put credentials in arguments because process listings can expose them.

Check the exit status of each operation that affects correctness. For a pipeline such as `producer | consumer`, Bash normally reports the last command's status; `set -o pipefail` changes that behavior, but requires a plan for expected failures and early-closing consumers. `set -e` has exceptions in conditions and compound commands; it is not a complete failure strategy. Send diagnostics to standard error and return a nonzero code when the overall job fails. Test paths containing spaces, wildcards, leading hyphens, and failing commands with synthetic data.

A comparison tool can use a nonzero status for a valid result. If its documentation defines `0` as match, `1` as differences, and `2` as error, capture the status immediately in the `else` branch and use `case` to handle it. Report `1` as a completed comparison with differences, and treat `2` or any unexpected status as an execution failure. Test all three outcomes with a fake command; don't apply these numbers to a different tool without checking its contract.

**Key takeaway:** Quoting preserves argument boundaries; streams carry results and diagnostics; the tool's documented exit codes tell you what happened.

## Further reading

- [BashGuide: Practices](https://mywiki.wooledge.org/BashGuide/Practices) — quoting, arrays, and checking command status.
- [Testing without real connectors](testing-without-real-connectors.md) — replacing external dependencies during tests.
