# mask-field

People choosing which fields a view masks.

Every field is on the masking list.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/mask-field
```

Manual:

```bash
cp -r skills/mask-field ~/.claude/skills/mask-field
```

## Command

```bash
python skills/mask-field/scripts/check.py check skills/mask-field/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
