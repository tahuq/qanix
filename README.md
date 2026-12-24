# qanix

qanix exists because type case on media types kept going wrong in our scripts.

Type case checks for media types (typescript, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Quick start

```sh
npx qanix sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Application/octet-stream is the safe default for unknown binary data. That alone justifies a check. Add the fact that parameters like charset are part of the media type and change its meaning.

## Setup

```sh
npm install github:tahuq/qanix
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Type and subtype are case-insensitive, parameter values may not be.
- File extensions map to types differently across operating systems.
- Browsers sniff content and may ignore a declared type unless nosniff is set.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N types |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads types incrementally, so memory use stays low.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Application/octet-stream is the safe default for unknown binary data. Parameters like charset are part of the media type and change its meaning. Type and subtype are case-insensitive, parameter values may not be. File extensions map to types differently across operating systems. Browsers sniff content and may ignore a declared type unless nosniff is set. Multipart boundaries must not appear inside any part body.

## Example run

```
[WARN] qanix type=1 application/octet-stream is the safe default for unknown bin
[WARN] qanix type=2 parameters like charset are part of the media type and chang
[OK] qanix type=3 type and subtype are case-insensitive, parameter values may 
[FIXABLE] qanix type=4 file extensions map to types differently across operating sy
[OK] qanix type=5 browsers sniff content and may ignore a declared type unless
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Everything is a command-line option. Results on stdout, errors on stderr.

## Releases

- No release yet.
