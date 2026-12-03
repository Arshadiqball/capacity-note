---
name: capacity-note
description: "Every number in the capacity note is already in the plan. Use when writing capacity, a load note, or a staffing line."
license: MIT
---

# Capacity note

Every number in the draft is already in the notes.

This is for People stating how much work fits in the week. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the notes. Use only numbers that appear there.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "notes": "The plan holds 3 builds and 1 fix.",
  "draft": "This week holds 3 builds and 1 fix."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the note it came from.

Ask: Ship it, or change it?
