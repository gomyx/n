# xamom

Small TypeScript command for peer report across version strings, written so the output can be committed and diffed.

xamom - peer report for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/n/releases) and [wiki](https://github.com/gomyx/n/wiki)

## Motivation

The short version: caret ranges treat 0.x versions differently from 1.x and above. Also, leading zeros in numeric fields are invalid.

## Running it

```sh
npx xamom sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A leading v is common in tags but not part of the semver grammar.
- Numeric pre-release identifiers compare numerically, others lexically.
- Build metadata after + is ignored for precedence.

## Getting it

```sh
npm install github:gomyx/n
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N versions |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Caret ranges treat 0.x versions differently from 1.x and above. Leading zeros in numeric fields are invalid. A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence. Pre-release versions sort before the release with the same core version.

## Sample output

```
xamom [note] version #1: caret ranges treat 0.x versions differently from 1.x and abo
xamom [pass] version #2: leading zeros in numeric fields are invalid
xamom [note] version #3: a leading v is common in tags but not part of the semver gra
xamom [note] version #4: numeric pre-release identifiers compare numerically, others 
xamom [pass] version #5: build metadata after + is ignored for precedence
xamom [note] version #6: pre-release versions sort before the release with the same c
xamom [note] version #7: caret ranges treat 0.x versions differently from 1.x and abo
xamom [repair] version #8: leading zeros in numeric fields are invalid
xamom [pass] version #9: a leading v is common in tags but not part of the semver gra
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

xamom only handles peer report for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
