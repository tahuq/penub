# penub

penub validates UUIDs and IDs for variant lint and reports problems in a stable, sortable format.

Variant lint checks for UUIDs and IDs (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about variant lint
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/penub/releases) and [wiki](https://github.com/tahuq/penub/wiki)

## Setup

```sh
npm install github:tahuq/penub
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx penub sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |

## The problem

Some systems store UUIDs with braces or without hyphens. That alone justifies a check. Add the fact that the nil UUID (all zeros) often slips through validation.

## Checks

- Uppercase and lowercase hex forms denote the same UUID.
- ULIDs use Crockford base32 and sort lexically by time.
- Byte order of UUIDs differs in some Microsoft formats.
- UUID version 7 is time-ordered, version 4 is random.

## Common questions

**Does it touch the original UUIDs and IDs?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Open an issue with the smallest identifier that shows the problem.

## Reference

Some systems store UUIDs with braces or without hyphens. The nil UUID (all zeros) often slips through validation. Uppercase and lowercase hex forms denote the same UUID. ULIDs use Crockford base32 and sort lexically by time. Byte order of UUIDs differs in some Microsoft formats. UUID version 7 is time-ordered, version 4 is random.

## Example run

```
[WARN] penub identifier=1 some systems store UUIDs with braces or without hyphens
[FIXABLE] penub identifier=2 the nil UUID (all zeros) often slips through validation
[WARN] penub identifier=3 uppercase and lowercase hex forms denote the same UUID
[OK] penub identifier=4 ULIDs use Crockford base32 and sort lexically by time
[FIXABLE] penub identifier=5 byte order of UUIDs differs in some Microsoft formats
[WARN] penub identifier=6 UUID version 7 is time-ordered, version 4 is random
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
