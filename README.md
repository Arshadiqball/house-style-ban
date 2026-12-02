# house-style-ban

Teams with a short list of words they do not say.

The required term appears. None of the banned words appear.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/house-style-ban
```

Manual:

```bash
cp -r skills/house-style-ban ~/.claude/skills/house-style-ban
```

## Command

```bash
python skills/house-style-ban/scripts/check.py check skills/house-style-ban/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
