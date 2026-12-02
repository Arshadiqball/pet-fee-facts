---
name: pet-fee-facts
description: "Checks a pet request against the application. Use when asking to add a pet or confirming a pet fee."
license: MIT
---

# Pet fee facts

The pet name and the fee are copied from the application. No extra fee.

This is for Renters adding a pet the lease already priced. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the records first. The draft may use only names, dates, and amounts copied from those records.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "records": "Dog named Pixel. Pet fee 35 each month. Unit 4B.",
  "anchor": "pet fee",
  "fact": "dog named Pixel",
  "draft": "Please add the dog named Pixel. The pet fee is 35 each month for unit 4B."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the record each number came from. Do not send it.

Ask: Ship it, or change it?
