# majat

majat handles key score for TOML files with no configuration and no third-party packages.

majat - key score for TOML files, in Python


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about key score
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/majat/releases) and [wiki](https://github.com/gomyx/majat/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/majat
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m majat sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N tables |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

It is easy to assume this is solved. It is not: arrays of tables ([[x]]) and plain arrays look similar but behave differently, while a table cannot be defined twice, even with the same keys.

## What it catches

- Integers are 64-bit, so larger values must be strings.
- Local date-times carry no offset and are easy to misread as UTC.
- Dotted keys and table headers can define the same table in conflicting ways.

## Questions

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Arrays of tables ([[x]]) and plain arrays look similar but behave differently. A table cannot be defined twice, even with the same keys. Integers are 64-bit, so larger values must be strings. Local date-times carry no offset and are easy to misread as UTC. Dotted keys and table headers can define the same table in conflicting ways. Inline tables cannot span multiple lines in TOML 1.0.

## Sample output

```
majat [note] table #1: arrays of tables ([[x]]) and plain arrays look similar but b
majat [repair] table #2: a table cannot be defined twice, even with the same keys
majat [repair] table #3: integers are 64-bit, so larger values must be strings
majat [note] table #4: local date-times carry no offset and are easy to misread as 
majat [pass] table #5: dotted keys and table headers can define the same table in c
majat [pass] table #6: inline tables cannot span multiple lines in TOML 1.0
majat [repair] table #7: arrays of tables ([[x]]) and plain arrays look similar but b
majat [pass] table #8: a table cannot be defined twice, even with the same keys
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
