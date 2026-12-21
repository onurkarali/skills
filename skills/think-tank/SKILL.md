---
name: think-tank
description: Tests a feature idea before anyone builds it. Breaks the idea into claims about the need, the benefit and the solution, gathers evidence from the user's data, the code and outside sources, has separate reviewers try to refute each claim, and reports which claims held. Use when the user wants to validate, prove or stress-test a feature idea, asks "should we build this", or says think tank.
---

# Think tank

This skill decides whether a feature idea deserves to be built. It does not design the feature and it does not write the feature. Its output is a verdict on each claim the idea rests on, the evidence for it, and what to do next.

The reason it exists: the first confident answer to "should we build this?" is often wrong in ways that only show up when someone checks. The method below is built to catch those errors before they turn into work.

## The rule everything else follows from

A claim is worth nothing until someone who did not make it has tried to break it against the primary source. Your own summary of a file, a paper or a dataset is a claim. So is a subagent's report.

Do not give a recommendation before stage 4. If the user asks for your opinion first, give it, label it as untested, and list which parts of it the run will check.

## Stage 1: write the claim ledger

Break the idea into claims that evidence could prove wrong. Use these four groups, in this order, because each group is pointless if the one before it fails.

1. **Need.** The problem exists, for whom, and how often. "Users forget to do X" is a need claim.
2. **Cost of the status quo.** Leaving the problem alone has a cost someone can measure. This is separate from need: a thing can be skipped often and not matter.
3. **Benefit.** The thing the feature automates or improves is itself worth doing. Check this even when it seems obvious. If the feature automates an existing action, ask whether that action has ever been shown to help.
4. **Solution.** Each mechanism the idea depends on works as assumed in this codebase, and beats the alternatives.

Always include these rival solutions in group 4: do nothing, a smaller version of the same idea, what already exists that covers part of it, and removing the need instead of serving it.

Write each claim as one sentence with the evidence that would refute it. Put your own first-answer claims in the ledger too. They get no exemption.

## Stage 2: gather evidence from independent sources

Use at least three kinds of source, because they fail in different ways:

- **The user's own data.** Logs, history, usage records, transcripts. This is the only source that shows what really happened, and it is usually one person.
- **The code as it stands.** What exists, what is missing, what the code's own comments and tests say.
- **Outside sources.** What other products do and what has been measured in published work.

Run these in parallel with separate subagents when the reading is wide. Do one of them yourself so you know the material. Brief each researcher with the question and what you already know, and tell it you are not looking for confirmation. See [briefs.md](briefs.md) for the wording that worked.

Rules for every researcher:

- Every claim carries its source: a file and line, a command and its output, or a URL and a quoted passage.
- "Not found" and "could not determine" are answers. Ask for them by name.
- Read-only. Say which commands write, because a command that looks like a read sometimes logs or updates counters.
- Private data stays out of web searches and out of reports. Ask for counts and ids, not contents.

When a report comes back, check its two or three most important claims against the files yourself before you repeat them to the user.

## Stage 3: refutation

Give the ledger and the evidence pointers to fresh reviewers. Do not give them your conclusions. Ask each one to refute every claim: re-derive the numbers, read the primary source, and say whether the evidence supports the claim as worded even if the evidence is true.

Split it in two, since the skills differ:

- **Outside claims.** The reviewer fetches each source and reads the raw page. Quotes that came through a summarising tool or a search snippet have not been read by anyone yet. Ask for the task the study ran, the sample size, the number of runs, who measured it, and whether numbers quoted side by side come from the same experiment.
- **Inside claims.** The reviewer recomputes each number from the data and looks for the confound an author would skip. Let it look beyond the sources you named. The deciding evidence is often in a place nobody pointed at.

Ask for one verdict per claim (holds, holds with a caveat, weakened, refuted, cannot tell) and for the wording a careful writer is allowed to use.

Things a refutation pass typically catches, so look for them:

- A before-and-after comparison with one data point on each side.
- Data that silently lost records, which made every count after the loss wrong.
- A number from a different domain presented as if it applied here.
- "Nobody does X", refuted by one counterexample.
- A quote attached to the wrong feature of the product it came from.
- A cause assumed from timing, when the record showed the event happened for another reason.

## Stage 4: verdict

Report to the user in this order:

1. One sentence: validated, not validated, or validated in part, and whether to build.
2. The ledger as a table: claim, verdict, the evidence in one line. Mark which rows you checked yourself and which rest on a reviewer.
3. What this means for the idea, in the user's terms.
4. What to do instead or first, in order. Prefer the cheapest step that would change the decision, which is usually a measurement.
5. Anything the run found that is outside the question and matters anyway.
6. What you got wrong on the way. Name the claims you made earlier that did not survive.

Keep "unproven" separate from "refuted". Unproven means the next step is a measurement. Refuted means drop it.

An idea can fail this and still be right. Say what evidence would change the verdict.

## Costs and consent

- Tell the user up front that the run uses several subagents and roughly how many.
- Never spend money to gather evidence without asking first: paid API runs, benchmarks, anything billed. Bring the design and the cost, then wait.
- Never query production, deploy, or change data to get evidence. If production data would settle a claim, say which query would do it and leave it to the user.
- Experiments run on copies, in a scratch directory, and the copies are deleted afterwards.

## When not to use this

A small change that is cheap to build and cheap to undo does not need a think tank. Build it and look. Use this when being wrong is expensive: weeks of work, a change to what the product promises its users, or anything that acts on user data without being asked.
