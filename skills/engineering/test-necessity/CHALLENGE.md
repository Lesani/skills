# The challenge

Two model families make different mistakes. That only helps when the second one does not see the first one's answer. A second model that is shown a plan mostly agrees with it.

## Who
The model that runs the skill leads. The other family challenges: Astra for an Opus lead, Opus for an Astra lead. Use the newest version that the owner's own provider offers, and name the provider explicitly. Never fall back to another provider.

- From Claude Code: the project's wrapper for GPT if there is one, else
  `timeout 900 pi -p --no-session --model <provider>/<astra-model> --tools read,grep,find,ls "$(cat brief.md)" </dev/null`
- From pi or Codex: `timeout 900 claude -p --model opus --tools "Read,Grep,Glob" < brief.md`

The challenger only reads. Write a diff to a file and name the file in the brief.

If the other family cannot be reached, give the same briefs to a fresh agent of your own family, write "one model family only" in the report, and remove no tests.

## Call 1: gaps
Before you read the answer, your own list must be written down. Fill in the brackets and add nothing about your list, your tests or your opinion.

```
You challenge the tests of a project. Read only. At most 40 tool calls, at most 400 words.
Scope: [area, or the file with the diff]
What it must do: [requirements, issue texts, or "derive it from the code and its callers"]
Existing tests: [paths of all suites that reach the scope]
Bugs fixed here: [commits or issues, or "none"]

Give at most 3 items, the most harmful for users first. For each:
1. Guarantee: one sentence, as a promise to a user or caller.
2. Mistake: a change to the product code that a competent developer could really make and that
   breaks it. Give file:line, the changed code and who is harmed. It must compile. Place it where
   the product decides, not in a helper that only tests call.
3. Existing protection: the test that you expect to catch it, or "none found".
Do not invent unlikely mistakes to fill the list. Fewer than 3, or none, is a good answer.
```

Try a mistake that has a credible cause and a real consequence, also when you doubt the gap. Settle a disagreement by running the fault, not by voting. Drop the rest with one line.

## Call 2: siblings
Only when you strengthened or added a test, and only after it is frozen. One call for all guarantees. Do not show the tests or the faults that you tried.

```
Read only. At most 30 tool calls, at most 300 words. Do not open test files.
For each guarantee below, give one mistake in the product code that breaks it and that is easy to
overlook: not the obvious one, but one a competent developer could really make. Give file:line and
the changed code. It must compile, and a user or caller must be able to notice the effect.
[guarantees, one sentence each, with the product files]
```

A sibling that does not change behavior proves nothing: say so and drop it. Do not ask again.
