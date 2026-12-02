# redis-ttl-lock

People setting a TTL from the cache note.

The TTL seconds are the number in the note.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/redis-ttl-lock
```

Manual:

```bash
cp -r skills/redis-ttl-lock ~/.claude/skills/redis-ttl-lock
```

## Command

```bash
python skills/redis-ttl-lock/scripts/check.py check skills/redis-ttl-lock/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
