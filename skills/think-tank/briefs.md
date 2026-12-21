# Briefs for the think tank's subagents

A subagent knows only what the brief says. Each brief below is a skeleton. Fill in the angle-bracket parts and keep the rules.

## Researcher: outside sources

```
Research task (web reading only, change nothing on disk). I am evaluating a design
decision for <one neutral sentence about the product area>. Today: <what the product
does now>. I need to know how other systems handle this and what evidence exists.
Do not try to confirm any particular answer. Report what you find, including
evidence against.

Privacy: in searches and URLs use only generic terms and the public names below.
No personal names, emails or local paths.

Questions:
Q1. For each of <named systems>: <how it handles the problem>, with source.
Q2. Is there measured evidence that <the thing> helps? Give numbers and conditions.
    Also look for evidence that it hurts.
Q3. Is there evidence that <the need claim> is true or false for other products?
Q4. Does a design like <the proposed mechanism> exist already? How does it handle
    <the hard part>?

Rules:
- Every claim carries a URL and a short quoted passage. Fetch the page.
- Say for each quote whether you read the raw page or a tool summarised it.
- What you could not verify goes under "Unverified" with what you tried.
  "Not found" is a useful answer. Do not fill gaps with guesses.
- Give the date of each source.
- Separate vendor claims from independent measurements.

Return: a table for Q1, sections for Q2 to Q4, "Unverified", then the three
findings you think are strongest and the three you think are weakest.
```

## Researcher: the code

```
Read-only investigation. Do not edit, create or delete files. Do not run anything
that writes: <name the commands that look harmless and are not>.

Repos: <paths, one line each on what they are>.

Context: <the proposal in two sentences>. I need facts to test whether <the
assumption> is real. Report what the code says, including anything that makes the
proposal harder than it sounds. I am not looking for confirmation.

Answer each with file and line:
A. <how the existing behaviour works today, step by step>
B. <what code already exists for each part of the proposal, and what is missing>
C. <what the user sees or approves today, what changes silently, what can be undone>
D. <what could break: concurrency, failure paths, data that could be lost>
E. <where and when the new thing would run, and where it could not>
F. <is there any record from which the need could be counted>
G. <cost of the existing behaviour: sizes and counts, no contents>

Return: a table for A and B, short sections for C to G, then "Things that make the
proposal harder than it sounds", then "Could not determine".
```

## Reviewer: refute the outside claims

```
You are an adversarial fact-checker. Web reading only. Below are claims a design
review intends to rely on, each with its source. Most quotes were extracted by a
summarising model and never checked against the raw page. Try to refute each one:
fetch the primary source, find the passage, and decide whether the claim as worded
is supported, overstated, out of context, or wrong. Assume nothing is right until
you have seen it.

For each claim: verdict (CONFIRMED / OVERSTATED / WRONG / COULD NOT VERIFY), the
exact passage with URL and section, and what a careful writer is allowed to say.
If a page blocks you, try another official copy, then say COULD NOT VERIFY. Never
fill in from memory.

Claims:
E1. <source URL>. Claimed: <numbers and quotes>. Also report: <the task, the kind
    of data, the baseline, the number of runs, whether paired numbers come from
    the same experiment>.
...
En. General claim: "<a universal such as nobody does X>". Try to find a counterexample.

End with the claims that must be reworded or dropped, and the two findings most
likely to mislead a reader if quoted without their caveats.
```

## Reviewer: refute the inside claims

```
You are an adversarial reviewer. A design review is about to rely on the claims
below about a codebase and one user's data. Try to refute each: re-derive it from
the files, look for the counter-evidence a motivated author would skip, and check
whether the evidence, even if true, supports the claim as worded.

Limits: read-only on <paths>. Do not run <commands that write>. You may create
files only under <scratch directory>. Do not print <private contents>; counts and
ids only. You may read other local sources if they bear on a claim; say which.

Claims:
C1. <the claim>. Evidence offered: <where it came from>. Attack: <what else could
    show the same thing happened or did not; is the data complete; is the field
    reliable>.
C2. <a number>. Re-derive it. Attack: <survivorship, imports, bulk events>.
C3. <a causal reading>. List every confound you can establish from the data.
...
Cn. <a claim worth measuring>. Copy the data to scratch, work only on the copy,
    confirm the tool does not write before running it, report the counts, and say
    plainly what the counts do and do not show.

Per claim: verdict (HOLDS / HOLDS WITH CAVEAT / WEAKENED / REFUTED / CANNOT TELL),
the evidence, and the wording a careful writer may use. Finish with the three
weakest claims and why.
```

## Reading a report when it comes back

- A subagent's report is a claim. Check the two or three points your verdict will lean on against the files before passing them on.
- When a reviewer's finding contradicts something you told the user, say so in your next message, and name what you got wrong.
- A reviewer may notice something outside the question. Carry it to the verdict under its own heading.
