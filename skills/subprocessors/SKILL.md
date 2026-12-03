---
name: subprocessors
description: "Copies processor names from the vendor list. Use when writing a subprocessor list, a vendor aside, or a data-flow note."
license: MIT
---

# Subprocessor list

Every name is copied from the vendor list.

This is for People listing who else handles the data. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the vendor list. Copy the names.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "vendors": "Mailhost sends the invoices. Storebox keeps the files.",
  "lines": [
    "Mailhost sends the invoices",
    "Storebox keeps the files"
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the names.

Ask: Ship it, or change it?
