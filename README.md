# subprocessors

People listing who else handles the data.

Every name is copied from the vendor list.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/subprocessors
```

Manual:

```bash
cp -r skills/subprocessors ~/.claude/skills/subprocessors
```

## Command

```bash
python skills/subprocessors/scripts/check.py check skills/subprocessors/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
