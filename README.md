# qanix

A tiny Python checker: escape seqs for INI and config files, readable in one sitting.

Escape seqs checks for INI and config files (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about escape seqs
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/qanix/releases) and [wiki](https://github.com/tahuq/qanix/wiki)

## The problem

What goes wrong in practice: inline comments after a value are part of the value for some parsers; and separately, section names may or may not be case-sensitive.

## Setup

```sh
pip install git+https://github.com/tahuq/qanix
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m qanix sample.ini
```

From code:

```python
from main import run

code = run(["--stop", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |

## Checks

- Repeated keys either override, append or raise, depending on the library.
- Keys outside any section are accepted by some parsers and rejected by others.
- There is no INI standard; every parser picks its own comment and escape rules.

## Common questions

**Does it touch the original INI and config files?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest setting that shows the problem.

## Reference

Inline comments after a value are part of the value for some parsers. Section names may or may not be case-sensitive. Repeated keys either override, append or raise, depending on the library. Keys outside any section are accepted by some parsers and rejected by others. There is no INI standard; every parser picks its own comment and escape rules. Line continuation with leading whitespace is a Python configparser feature.

## Example run

```
[OK] qanix setting=1 inline comments after a value are part of the value for some
[OK] qanix setting=2 section names may or may not be case-sensitive
[FIXABLE] qanix setting=3 repeated keys either override, append or raise, depending on
[WARN] qanix setting=4 keys outside any section are accepted by some parsers and re
[OK] qanix setting=5 there is no INI standard; every parser picks its own comment
[FIXABLE] qanix setting=6 line continuation with leading whitespace is a Python config
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
