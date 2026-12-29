# Python for DevOps

Python is a strong choice for automation that needs structured data, reusable functions, API clients, or clear error handling. The standard library provides useful building blocks without requiring a third-party dependency.

## Example: inspect a directory

```python
from pathlib import Path
import sys


def main() -> int:
    if len(sys.argv) != 2:
        print(f"Usage: {Path(sys.argv[0]).name} <directory>", file=sys.stderr)
        return 2

    directory = Path(sys.argv[1])
    if not directory.is_dir():
        print(f"Not a directory: {directory}", file=sys.stderr)
        return 1

    for path in sorted(directory.iterdir()):
        if path.is_file():
            print(path.name)
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Run with `python3 list_files.py /path/to/directory`.

## Useful standard-library modules

- `pathlib` for filesystem paths and files.
- `subprocess` for invoking external tools.
- `json` and `tomllib` for structured configuration data (TOML support requires Python 3.11+).
- `argparse` for command-line options and generated usage help.
- `logging` for configurable diagnostic messages.
- `urllib` for basic HTTP interactions when an additional client library is unnecessary.
- `unittest` for tests included with Python.

## Calling external commands safely

Pass arguments as a list and avoid `shell=True` unless shell semantics are specifically required and inputs are safely controlled.

```python
import subprocess

result = subprocess.run(
    ["git", "status", "--short"],
    check=True,
    capture_output=True,
    text=True,
)
print(result.stdout, end="")
```

`check=True` raises `subprocess.CalledProcessError` when the command fails. Catch specific exceptions at a boundary where you can add useful context, and report failures rather than silently continuing.

## Maintainable automation

- Separate argument parsing, business logic, and output where useful.
- Validate configuration and external data before acting on it.
- Use explicit timeouts for network and subprocess operations.
- Log what happened without logging credentials or sensitive payloads.
- Pin and review dependencies when third-party packages are needed.
- Add tests for normal behavior and meaningful failure cases.
- Make changes repeatable and provide a safe way to preview consequential operations.
