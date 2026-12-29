# daxaj

daxaj: point it at your TOML files, get a list of datetime audit findings, nothing more.

daxaj - datetime audit for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/n/releases) and [wiki](https://github.com/gomyx/n/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/n
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m daxaj sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N tables |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: a table cannot be defined twice, even with the same keys. Also, dotted keys and table headers can define the same table in conflicting ways.

## What it catches

- Inline tables cannot span multiple lines in TOML 1.0.
- Local date-times carry no offset and are easy to misread as UTC.
- Integers are 64-bit, so larger values must be strings.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

A table cannot be defined twice, even with the same keys. Dotted keys and table headers can define the same table in conflicting ways. Inline tables cannot span multiple lines in TOML 1.0. Local date-times carry no offset and are easy to misread as UTC. Integers are 64-bit, so larger values must be strings. Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Sample output

```
daxaj [note] table #1: a table cannot be defined twice, even with the same keys
daxaj [note] table #2: dotted keys and table headers can define the same table in c
daxaj [repair] table #3: inline tables cannot span multiple lines in TOML 1.0
daxaj [note] table #4: local date-times carry no offset and are easy to misread as 
daxaj [pass] table #5: integers are 64-bit, so larger values must be strings
daxaj [note] table #6: arrays of tables ([[x]]) and plain arrays look similar but b
daxaj [pass] table #7: a table cannot be defined twice, even with the same keys
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

daxaj only handles datetime audit for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
