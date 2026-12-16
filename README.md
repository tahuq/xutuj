# xutuj

xutuj exists because q values on media types kept going wrong in our scripts.

Q values checks for media types (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about q values
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/xutuj/releases) and [wiki](https://github.com/tahuq/xutuj/wiki)

## The problem

Browsers sniff content and may ignore a declared type unless nosniff is set. That alone justifies a check. Add the fact that type and subtype are case-insensitive, parameter values may not be.

## Quick start

```sh
npx xutuj sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- File extensions map to types differently across operating systems.
- Parameters like charset are part of the media type and change its meaning.
- Application/octet-stream is the safe default for unknown binary data.

## Setup

```sh
npm install github:tahuq/xutuj
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N types |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Browsers sniff content and may ignore a declared type unless nosniff is set. Type and subtype are case-insensitive, parameter values may not be. File extensions map to types differently across operating systems. Parameters like charset are part of the media type and change its meaning. Application/octet-stream is the safe default for unknown binary data. Multipart boundaries must not appear inside any part body.

## Example run

```
[WARN] xutuj type=1 browsers sniff content and may ignore a declared type unless
[WARN] xutuj type=2 type and subtype are case-insensitive, parameter values may 
[FIXABLE] xutuj type=3 file extensions map to types differently across operating sy
[WARN] xutuj type=4 parameters like charset are part of the media type and chang
[WARN] xutuj type=5 application/octet-stream is the safe default for unknown bin
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
