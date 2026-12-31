# annotation-guide-lint

This project is now part of [recordlint](https://github.com/mertefekurt/recordlint) as `recordlint check annotation-guide-lint`. This repository is archived.

Check annotation guides for ambiguous labels and missing tie-break rules.

It is a small command-line checker with no dependencies. Give it a file of short, plain-language records and it reports the ones that match a known problem.

## Checks

| Rule | Severity | Problem | Suggested fix |
| --- | --- | --- | --- |
| `ambiguous-label` | high | Ambiguous label guidance | Clarify label definition |
| `missing-examples` | medium | Examples are missing | Add positive and negative examples |
| `missing-tiebreak` | low | Tie-break rule missing | Define adjudication rule |

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/annotation-guide-lint.git
cd annotation-guide-lint
python -m pip install .
```

## Example

`examples/sample.txt` contains:

```text
label positive ambiguous examples missing tie_break none
```

```bash
annotation-guide-lint examples/sample.txt
```

```text
# annotation-guide-lint report

risk level: **high**
score: `9`
records scanned: `1`

## Findings

- **high** `ambiguous-label` in `line:1`: ambiguous label guidance
  - recommendation: clarify label definition
- **medium** `missing-examples` in `line:1`: examples are missing
  - recommendation: add positive and negative examples
- **low** `missing-tiebreak` in `line:1`: tie-break rule missing
  - recommendation: define adjudication rule
```

A record that passes every check looks like this:

```text
label positive definition clear examples 5 tie_break reviewer
```

## Options

- Input can be plain text (one record per line), CSV, JSON, or JSONL. The format is taken from the file extension; override it with `--format`.
- `--json` prints JSON instead of Markdown, and `--out FILE` writes the report to a file.
- `--fail-on low|medium|high` sets the lowest severity that fails the run (default: `high`).

Exit codes: `0` nothing at or above the threshold, `1` unreadable input, `2` findings at or above the threshold.

## Limitations

The rules are regular expressions over text ([rules.py](src/annotation_guide_lint/rules.py)). They recognise specific wording and do not parse real configuration or source files, so a clean report only means that none of these phrases appeared.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
ruff check .
```

## License

[MIT](LICENSE)
