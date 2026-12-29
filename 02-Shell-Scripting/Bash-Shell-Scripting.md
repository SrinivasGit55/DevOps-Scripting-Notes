# Bash Shell Scripting

Bash is useful for command-line automation on Linux and other Unix-like systems. It works well as glue between existing tools, but scripts should still handle inputs, errors, and quoting carefully.

## A minimal script

```bash
#!/usr/bin/env bash
set -euo pipefail

if [[ $# -ne 1 ]]; then
  printf 'Usage: %s <directory>\n' "$0" >&2
  exit 2
fi

directory=$1
if [[ ! -d "$directory" ]]; then
  printf 'Not a directory: %s\n' "$directory" >&2
  exit 1
fi

printf 'Files in %s:\n' "$directory"
find "$directory" -maxdepth 1 -type f -print
```

Save it as `list-files.sh`, make it executable with `chmod +x list-files.sh`, and run it with a directory path.

## Important basics

- Quote variable expansions, for example `"$directory"`, to preserve spaces and avoid unintended word splitting or glob expansion.
- Use `[[ ... ]]` for Bash conditionals and `(( ... ))` for arithmetic.
- Use `"$@"` to forward arguments as separate values; avoid unquoted `$*` or `$@`.
- Prefer `$(command)` for command substitution.
- Use `printf` for predictable formatted output.
- Check command availability and required files before starting work.

## Exit codes and pipelines

A command's exit status is available in `$?`, but check it immediately if needed. `set -euo pipefail` is a useful baseline: it catches many failures, unset variables, and failing pipeline components. It is not a substitute for understanding control flow; Bash has exceptions to `errexit`, so explicitly check commands when their failure needs special handling.

```bash
if ! command -v python3 >/dev/null 2>&1; then
  printf 'python3 is required\n' >&2
  exit 1
fi
```

## Safer scripting habits

- Avoid constructing commands as strings and passing them to `eval`.
- Quote paths and test with paths containing spaces.
- Use temporary files carefully and clean them up with a `trap` when appropriate.
- Do not print tokens, passwords, or other sensitive values.
- Be especially cautious with recursive deletion, broad wildcards, and production changes.
- Add a dry-run mode for scripts that make consequential changes.

For larger data-processing tasks, complex API work, or code that needs extensive unit testing, Python may be a better fit.
