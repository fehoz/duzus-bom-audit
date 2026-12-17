# duzus-bom-audit

Need bom audit for CSV files without pulling in a framework? duzus-bom-audit does that one job in plain Python.

duzus-bom-audit: compact csv utility for bom audit (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about bom audit
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/duzus-bom-audit/releases) and [wiki](https://github.com/fehoz/duzus-bom-audit/wiki)

## Why

Two details cause most bugs here. First, mixed line endings appear when files are concatenated. Second, RFC 4180 is followed loosely; quoted newlines inside fields are common.

## Usage

```sh
python -m duzus-bom-audit input.csv
```

Or from code:

```python
from main import run

status = run(["--report", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Excel adds a BOM and may use semicolons in some locales.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets.
- Empty trailing columns change the field count per row.

## Install

```sh
pip install git+https://github.com/fehoz/duzus-bom-audit
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N rows |
| `--report json` | print findings as one JSON object per line |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Mixed line endings appear when files are concatenated. RFC 4180 is followed loosely; quoted newlines inside fields are common. Excel adds a BOM and may use semicolons in some locales. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Empty trailing columns change the field count per row. Header names often differ only in case, spaces or punctuation.

## Example report

```
duzus-bom-audit: row 1: fix - mixed line endings appear when files are concatenated
duzus-bom-audit: row 2: fix - RFC 4180 is followed loosely; quoted newlines inside fields 
duzus-bom-audit: row 3: warn - Excel adds a BOM and may use semicolons in some locales
duzus-bom-audit: row 4: warn - numeric-looking IDs lose leading zeros when opened in spread
duzus-bom-audit: row 5: ok - empty trailing columns change the field count per row
duzus-bom-audit: row 6: ok - header names often differ only in case, spaces or punctuatio
duzus-bom-audit: row 7: warn - mixed line endings appear when files are concatenated
duzus-bom-audit: row 8: ok - RFC 4180 is followed loosely; quoted newlines inside fields 
duzus-bom-audit: row 9: warn - Excel adds a BOM and may use semicolons in some locales
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
