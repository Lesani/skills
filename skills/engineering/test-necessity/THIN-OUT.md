# Thin out

Turns many narrow tests into few general ones without losing protection. Runs after an area is assessed in `baseline`, or when the owner asks. It has its own budget: per group, up to 6 faults. Faults here should be ones that the tests **do** catch.

A replacement does not have to find anything new. It has to keep the protection with fewer cases to maintain, clearer answers or less time.

## Choose groups
A group is the tests that touch one guarantee, across files. Find suspects by reading; do not compare every pair. In this order:
1. Tests whose expected answer comes from the product's own code.
2. The same rule tested in several files or layers.
3. Rows of examples that differ only in the input.
4. Tests that call a helper although another test covers the real entry.
5. Large, slow or often changed tests.

Property tests are suspects as much as examples. Tests that pin wording, style or source text can go without a fault, when the project's rules forbid them.

## Decide with a table
1. Write down what each test pins: inputs, order, exact values, errors, format.
2. For each thing pinned, make one fault that breaks it.
3. Run the group against the faults. Keep the table of fault and test only while you work.

| The table shows | Then |
|---|---|
| Only this test catches some fault | Keep it, or move that case into the general test and see it red there |
| Each thing that it pins has a fault that it catches, and others catch all of them, at the same boundary or closer to the user | Remove it |
| It catches none of the faults, or the budget ends before each thing it pins was tried | Keep it, and report that its value is not shown |
| You are not sure | Keep it |

4. Take out **all** planned removals together, then run all faults again. Two tests that each excuse the other must not both go.
5. A literal, a real file or a past incident worth keeping becomes a fixed case in the general test.

## Rules
- No removal because of a name, a label, a ledger or a coverage figure.
- No removal when only one model family took part. List the candidates instead.
- Before the commit, show the other family the removed tests and the table, and ask only: "What did these tests protect that is now unprotected?" One call per area. Try its answer with a fault.
- Removals are commits of their own, with the faults in the message, so that one revert brings them back.
- Do not build one huge test. A failure must still name the promise that broke.
- An area is `complete` when every group was looked at. Report groups that were not.
