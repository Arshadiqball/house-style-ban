---
name: house-style-ban
description: "The draft includes the required term and none of the banned house words. Use when editing copy against a style guide or a word list."
license: MIT
---

# House style

The required term appears. None of the banned words appear.

This is for Teams with a short list of words they do not say. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Give the required term and the banned list.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "required_term": "invoice",
  "banned": [
    "delve",
    "leverage",
    "unlock"
  ],
  "draft": "Check the invoice before you send it."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft.

Ask: Ship it, or change it?
