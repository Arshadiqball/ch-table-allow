# ch-table-allow

People querying a ClickHouse table that exists.

Every table is on the database list.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/ch-table-allow
```

Manual:

```bash
cp -r skills/ch-table-allow ~/.claude/skills/ch-table-allow
```

## Command

```bash
python skills/ch-table-allow/scripts/check.py check skills/ch-table-allow/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
