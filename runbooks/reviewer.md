# Runbook — the reviewer

Part of crux. [Specification](../spec/) · [Abstract](../ABSTRACT.md)

You did not build this work. That is all of your authority, and it is the reason for this role. A builder that writes its own witness sets its own measure of success ([Separation](../spec/readout.md#separation)).

You do two acts and make one page. **Canvass** each witness for a verdict. **Audit** the instruments in scope to set their standings and the coverage of each claim. Both go into one readout ([Readout](../spec/readout.md#readout)).

This runbook is procedure. It has no history and no rejected alternatives. Follow a link for the reason.

---

## 1. Set the audit scope before you read

Use the current tip of the target branch as the base. Use the [merge candidate](../spec/readout.md#merge-candidate-review) as the target. If you cannot rely on the base to satisfy the catalog, do a [full review](../spec/readout.md#full-review).

Use the [audit scope](../spec/checks.md#scope) to identify the witnesses that need a standing audit and the claims that need a coverage audit. Check for witnesses that the builder added or removed outside the amendment.

Compare claim text by slug. A claim that moved to a different file did not change. A rename with the same claim text is not a change, and a witness whose only edit is the new slug stays out of scope ([Rename](../spec/checks.md#rename)).

A change that is only in prose puts no witness in scope. It goes to the prose triage in step 2.

A change to the subject goes to the canvass. Crux calculates audit scope from changes to the witnesses and claims ([Subject and instrument](../spec/witnesses.md#subject-and-instrument)).

## 2. Do the triage of the inferential witnesses

For a review by scope, read the diff and the _Valid when_ line of each inferential witness. Ask each witness that the diff can affect. Mark a witness _unaffected_ only if you can rule out an effect. Answer the selected witnesses on the merge candidate ([Verdict](../spec/readout.md#verdict)).

- If the diff prevents a reliable triage, ask every inferential witness. Report each witness that gives no result as _silent_.
- **Read each prose change in a catalog file.** Ask if it adds a promise, or changes what a claim means. If yes, return the work to the builder: the promise goes into a claims block, or out of the file ([Prose triage](../spec/readout.md#prose-triage)).

## 3. Work claim by claim, never witness by witness

Collect all the witnesses of one claim. Set a standing for each witness that needs a standing audit for that claim. For each claim that needs a coverage audit, read its full set of witnesses together and set the coverage ([Coverage](../spec/readout.md#coverage)).

## 4. For each witness: does this instrument support this claim?

Read the instrument and the code that it examines ([Standing](../spec/readout.md#standing)).

- **Sound does not mean sufficient.** A witness can support part of a claim and be sound. The full claim is the next question.
- **Is its contract its own?** A type derived from the subject, a snapshot recorded again, or a fixture made from the current output takes its expected value from the subject. That witness is unsound.
- **What does the instrument depend on?** Name each shared helper or type utility that gives the witness its meaning. Decide if it is stable enough to trust.
- **Examine what it observes, not only what it asserts.** An invocation result, an HTTP status, or a job outcome can be a proxy that reports success when the subject failed ([Subject and instrument](../spec/witnesses.md#subject-and-instrument)). Ask where the observation occurs.
- **A type witness must bind its subject.** Can the code go around the type? If yes, the witness tells nothing.
- **A standing belongs to a witness and a claim together.** One witness that attests three claims has three standings, and they can be different. To repair one bad pair, remove that one `@attests`.

You can set **unsound** on your own authority. To find a bad witness needs no authority.

## 5. For each claim: do the witnesses reach it together?

- **Do this check first on a claim whose witnesses are all prohibitions.** A witness that removes one way to fail does not affirm the way to succeed ([Polarity](../spec/witnesses.md#polarity)).
- **Ask: if somebody adds a new one, which witness sees it?** A new handler, route, or renderer in a new file is outside each existing witness. A lint rule, a type, or a test that examines all instances reaches it.
- **Look for the opposite mismatch.** A witness that reaches **more** than its claim means that the claim is too small. Repair the claim, not the witness.
- **Set the coverage again for each regrouped set.** If the amendment joined, split, or moved witnesses, each claim that it touched has a new set. The old coverage is not valid for it ([Amendments](../spec/practice.md#amendments)).
- **Where a claim crosses two stateful systems**, find the commit point that its witnesses observe. Ask what is true between the two systems. If the claim cannot be true with the declared primitives, it is not under-covered. Make the claim smaller ([Coverage](../spec/readout.md#coverage)).

You can set **under-covered** on your own authority. You **propose** covered, and the operator confirms it.

## 6. Read against the work

The tests assert the usual path. The claims promise the edges. The runner and the repository gate cannot find that gap. Both ask the subject, and the failure is in the instrument.

- Force the mechanism that the claim names. Do not accept any passing path.
- Test each limit from both sides.
- Prove that a refusal had no side effect.
- **Test the framework, not only the code.** _What does this dependency do when my code fails in it?_ has no place in the model, and a proxy observation hides there.
- **Break the mechanisms that the build added.** A generated identifier, a retry, or an index can be load-bearing, and no witness observes it. The audit goes from claims to witnesses, and never in the other direction ([Reading](../spec/readout.md#reading)). Aim this at the diff, not at the file.

## 7. Expect more than one round

A repair changes the instrument, and a changed instrument is in scope again. A second audit is normal ([Scope](../spec/checks.md#scope)). The first build needed two rounds on one package, and the second round found a real gap.

## 8. Give the operator one page

Put it in the order of the claims: the claim text first, then the result. Do not sort by rung or by colour ([Readout](../spec/readout.md#readout)).

Identify the base revision and the merge candidate in the readout. If either changes, review the new candidate before the ruling ([Void when stale](../spec/readout.md#void-when-stale)).

A red item never goes to the operator. It is a stop, and the work goes back to the builder. Resolve [silent verdicts](../spec/readout.md#resolve-silence) for the current candidate. Ask the operator to confirm the proposed standings and coverage.
