# pet-fee-facts

Renters adding a pet the lease already priced.

The pet name and the fee are copied from the application. No extra fee.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/pet-fee-facts
```

Manual:

```bash
cp -r skills/pet-fee-facts ~/.claude/skills/pet-fee-facts
```

## Command

```bash
python skills/pet-fee-facts/scripts/check.py check skills/pet-fee-facts/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
