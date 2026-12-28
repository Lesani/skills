---
name: test-necessity
description: Finds the few behavioral guarantees that existing tests do not protect, strengthens or adds the smallest general test for each, and proves it by breaking the code. Can also thin out a suite that has grown too large. Two model families (Claude Opus and GPT Astra) challenge each other. Use at the end of a sprint, for a one-time pass over a whole project, when a fixed bug needs a test, when deciding what tests a change needs, or when there are too many or too specific tests.
---

# Test necessity

The unit that gets a test is a **guarantee**: one promise the code makes, at the boundary where it can be broken. Not a bug, a function, a ticket or a changed line. A bug is evidence that a guarantee needs a look. It is not an order for a test.

A new test is **necessary** when a plausible mistake with a real consequence gets past today's tests, and the new test catches it. Both halves are shown by running, not by argument.

**No new tests is a good result.** Never aim for a number of tests, a coverage figure or a share of property tests.

## Modes

| | `sprint` (default) | `baseline` |
|---|---|---|
| Scope | The diff since the sprint began, with its dependencies, settings and interfaces, and the bugs fixed in it | The whole project, one area at a time |
| Per round | At most 3 guarantees, each with 1 fault and 1 sibling | The same, one round per area. A second round only for a serious risk that is left |
| Then | Report | [THIN-OUT.md](THIN-OUT.md), area by area |

These are ceilings, not targets. Stop when no candidate has a real consequence. Serious risks beyond the ceiling go into the report as open. Never call them covered.

## Steps

### 1. Get a green start
Read the project's rules for tests. They win over this page; report a rule that contradicts it, such as "one test per bug".

List every suite that reaches the scope, also slow ones and those of other components, and what the normal gate runs. Run them and write down the **number of tests passed and skipped**. A suite that is skipped or does not start is not a pass: fix the setup first.

In `baseline`, first map what the product does, not how the tests are sorted: saving, rights, sync, exchange between components, what users do. Write one line per area (see Record). Start where a mistake costs most.

### 2. Name the guarantees
Write each as one sentence that a user or a caller would understand, without a bug number: "A removed device can never read a message again." Bugs belong under one guarantee when they share the promise, the boundary, and an independent way to know the right answer. There is no limit to how many.

Order by consequence: lost data, wrong rights or privacy, broken exchange between programs, wrong results, then the rest. Leave out changes without an effect on behavior.

### 3. Ask the other model family
Freeze your list. Then ask for the **gaps** that the other family sees, without showing yours: [CHALLENGE.md](CHALLENGE.md), call 1. Put both lists together, order them again, and take the top 3. Name what you put off. In `sprint`, a risk outside the scope is only reported.

### 4. Try to break it first
Put one plausible fault per guarantee into a throwaway copy, **where the product makes the decision**. Run the fast suites. Run the slow ones only on faults that got past.

- **Caught:** a test fails that passed at the start, because of the wrong behavior. A crash of the fixture, a compile error or a timeout is not a catch. Rerun a surprising failure alone.
- **All caught:** write nothing. Say which fault was tried; do not claim more than that.
- **Missed:** the fault really changes required behavior, and every suite that reaches it ran to the end and stayed green with the expected number of tests. That is a gap. Go on.
- **Inconclusive:** anything else. Report it. Do not add a test because of it.

### 5. Close the gap with the cheapest step that is enough
1. Strengthen a test that exists: a better expected answer, a wider input, the real entry point. Keep everything that it checked before; dropping some of it is a removal, and [THIN-OUT.md](THIN-OUT.md) applies.
2. Add one test, in the simplest form that fits:

| Form | When |
|---|---|
| Example | One exact sequence, file format or value matters |
| Table | A handful of cases that really differ |
| Property | A rule over many inputs, where variation finds different mistakes |
| State machine | The order of events decides |

3. Leave it open, with the reason in the report.

When a type or a constraint would make the mistake impossible, propose that. Change product code only when that is part of your task.

One test per guarantee is normal. Do not join unrelated promises, and do not wrap an example in a generator to call it a property.

### 6. Make the test honest
- It enters where the caller enters. It does not hand the code the answer, and it does not call a helper that the product might forget to call.
- The expected answer comes from the promise, a simple model or a literal. Never from the product's own comparison, constant or function.
- It checks that everything required is there. An empty result must not pass.
- It forces the risky inputs and asserts that they occurred. A high run count proves nothing.
- It tells the expected error from every other error, and a failure names the input or step.
- New code uses no sleeps and no wall clock. Leave inherited fixtures as they are.
- No pinned wording, style or source text.

### 7. Prove it
1. Red with the fault from step 4, for the right reason.
2. Freeze the test. Only now get the **siblings**: [CHALLENGE.md](CHALLENGE.md), call 2. Drop one that only repeats the first fault in another spelling. Run each alone. It counts only when the new or strengthened test itself goes red for the right reason. Without a usable sibling, report the general rule as unverified.
3. When a sibling gets past, improve the test once. That sibling then proves the repair, not the general rule: say so, or narrow the guarantee to what is proven.
4. All faults out, the normal gate green, the count from step 1 plus your changes, no fault left in the diff.

A test that was never red is a draft. If no fault can be put in, report it as "unverified". When the test finds a bug in today's code, report the bug. Do not bend the test.

## Working copy for faults
One copy beside the project, with its own build cache; never the shared one, or you test the wrong code. Keep it for all faults: apply a fault as a patch, run, take it back, check that the diff is empty. Work within the load that the machine can take.

## Record
- The guarantee stands as one sentence at the test. There is no ledger of bugs and tests.
- `baseline` keeps one checklist, one line per area: `pending`, `assessed`, `thinning: <next group>`, `complete`, or `revisit: <risk>`. Resume from it. Delete it at the end.

## Report
At most 15 lines: guarantees looked at; what was strengthened, added, removed or left open; faults and siblings caught and missed, as numbers; tests and lines before and after; bugs found; what did not run; whether both model families took part.
