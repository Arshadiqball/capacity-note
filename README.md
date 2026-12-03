# capacity-note

People stating how much work fits in the week.

Every number in the draft is already in the notes.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/capacity-note
```

Manual:

```bash
cp -r skills/capacity-note ~/.claude/skills/capacity-note
```

## Command

```bash
python skills/capacity-note/scripts/check.py check skills/capacity-note/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
