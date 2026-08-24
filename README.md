# Bugfix, week two

A small library lending service with one bug in it.

## What you are being asked to do

Fork this repository and **name your fork `creovine-bugfix`**. Open it in VS
Code, and using Claude Code or Codex:

1. Ask the agent to explain the relevant code **before** you let it change
   anything.
2. Fix the bug.
3. Hand in your fork's link, plus two exchanges where you corrected the
   agent's direction.

Change only what the bug needs. Feeding the agent the whole codebase is wrong
and so is feeding it one file.

## The symptom

A member kept a book for most of a year. The book costs £30 to replace. The
library charged them **£71.40**.

Nobody should ever be charged more than the book is worth. That is deliberate:
a fine larger than the book is one nobody pays, and past that point the library
would rather have the money than the book back.

Run the tests and you will see it:

```bash
npm test
```

One test fails. It tells you the rule that is broken. It does not tell you
where.

## What good looks like

- The bug is gone and nothing else changed.
- You can say **why** it happened, not just what you changed.
- You can say why the files you gave the agent were the right ones, and why
  the others were not.

Full marks needs a test that would have caught it. There is already one that
does; ask yourself whether it is enough, and whether the case that actually
broke is covered.

## Where things are

| File | What is in it |
| --- | --- |
| `src/library.ts` | The lending rules. |
| `src/fines.ts` | How a late return turns into money owed. |
| `src/members.ts` | Membership tiers and what each is allowed. |
| `src/catalogue.ts` | Books, copies, and which copies are out. |
| `src/library.test.ts` | What the rules are supposed to do. |

## A hint about hints

Do not ask your agent "where is the bug". Ask it to explain how a fine is
calculated, then read what it says against what the README claims should
happen. The gap between those two is the bug.
