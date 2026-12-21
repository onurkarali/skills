---
name: prove-change
description: Makes an agent prove a code change instead of asserting it works. Before editing, the agent writes the change as claims, each with a check that would fail if the claim were false; it then shows the check failing before the change and passing after, and reports claim by claim what is proven, what is unproven and what is taken on faith. Use when changing code that matters, when the user says prove it, or when a change is about to be reported as done.
---

# Prove the change

A change is done when a machine has checked every claim made about it, and not before. "I updated the function and it should work" is a claim with no proof.

The idea comes from work on formally verified code, where the agent writes the contract, the code and the proof together and the build succeeds only when no goal is left unproved. Most projects have no proof checker. They do have tests, type checkers, compilers and the running program. This skill applies the same loop with those.

## The four rules

1. **Contract first.** Write what must be true before you write the code.
2. **Every claim has a check that can fail.** A check that cannot fail proves nothing.
3. **Fix the code, never weaken the check.** If a check fails, the code is wrong until shown otherwise.
4. **Say what is taken on faith.** Anything not checked is listed, by name.

## Step 1: write the contract

Before editing, write the change as claims. Three kinds:

- **Ensures.** What the change must make true. "The search returns a record when the query matches its title."
- **Preserves.** What must stay true. "A read still changes no file." "Existing callers get the same fields."
- **Requires.** What the change assumes about its inputs or its callers. "Every record has an id." For each one, say who guarantees it.

Write each claim so that a specific input and a specific observed result would show it false. Include the edge cases in the claims themselves: empty input, the boundary value, the largest size, the second run, the concurrent writer.

Show the contract to the user when the change is large or the intent is unclear. The contract is what a person should review. It is far shorter than the diff, and a wrong contract makes every proof below it worthless.

## Step 2: attach a check to each claim

Pick the strongest check the project supports, in this order:

1. The type checker or compiler rejects the wrong program.
2. A property or exhaustive test over the input space.
3. An example test with the edge cases named in the contract.
4. A run of the real program with its output captured.
5. A measurement on real data, with the script kept.

Reading the code and concluding it is right is not on the list.

## Step 3: watch the check fail

Run each new check before the change, or against the change with the key line removed. It must fail, and for the reason the claim names. A check that passes before the change is testing something else.

For a "preserves" claim the check passes before and after. Prove that it can fail by breaking the property on purpose once, then restore the code.

## Step 4: make the change, then discharge every claim

Run every check. Then run the project's own full suite, because the contract only covers what you thought of.

When a check fails:

- Fix the code.
- If the check itself is wrong, say so, say why, and get the user's agreement before changing it. A changed check is a changed contract.
- Never delete a failing test, loosen an assertion, add a skip, catch and ignore the error, or special-case the test input to get to green.

## Step 5: report the ledger

End with one table. Nothing is called done outside it.

| Claim | Check | Failed before | Passes after | Status |
|---|---|---|---|---|
| one sentence | the command or test name | yes / not shown | yes / no | proven / unproven / on faith |

Then three short lists:

- **Unproven.** Claims with no passing check, and what would prove each.
- **Taken on faith.** What the proofs rest on and nobody checked: external services, code you did not read, the test data being representative, behaviour on other platforms, anything mocked.
- **Checks changed.** Every existing test or assertion you edited or removed, with the reason.

Give the exact commands and their real output, trimmed. If a check was not run, the row says "not run".

## What this does not give you

A passing check proves the claim for the inputs the check covers. It does not prove the contract says what the user wanted. That review stays with a person, and the ledger exists to make it quick.

## When a lighter touch is fine

Renames, comments, formatting and documentation need the build to pass and nothing more. Use the full loop when the change alters behaviour, touches user data, or will be reported to someone as working.
