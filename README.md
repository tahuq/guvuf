# guvuf

Use guvuf when you want long score on file paths to fail loudly in CI instead of quietly in production.

Long score checks for file paths (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about long score
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/guvuf/releases) and [wiki](https://github.com/tahuq/guvuf/wiki)

## Quick start

```sh
python -m guvuf sample.path
```

From code:

```python
from main import run

code = run(["--apply", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: Unicode file names may be stored in NFC or NFD depending on the OS; and separately, case-insensitive file systems make Readme.md and README.md collide.

## Setup

```sh
pip install git+https://github.com/tahuq/guvuf
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Windows accepts both slashes but some APIs only one.
- Reserved names like CON and NUL cannot be files on Windows.
- Path length limits differ between systems and APIs.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N paths |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |

## Not supported

No automatic repair of broken paths; they are listed instead.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads paths incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Unicode file names may be stored in NFC or NFD depending on the OS. Case-insensitive file systems make Readme.md and README.md collide. Windows accepts both slashes but some APIs only one. Reserved names like CON and NUL cannot be files on Windows. Path length limits differ between systems and APIs. Symlinks can make two different paths point to one file.

## Example run

```
[FIXABLE] guvuf path=1 Unicode file names may be stored in NFC or NFD depending on 
[OK] guvuf path=2 case-insensitive file systems make Readme.md and README.md c
[OK] guvuf path=3 Windows accepts both slashes but some APIs only one
[WARN] guvuf path=4 reserved names like CON and NUL cannot be files on Windows
[FIXABLE] guvuf path=5 path length limits differ between systems and APIs
[WARN] guvuf path=6 symlinks can make two different paths point to one file
[WARN] guvuf path=7 Unicode file names may be stored in NFC or NFD depending on 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
