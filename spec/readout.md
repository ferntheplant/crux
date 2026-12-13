# The readout

How belay measures a change against the catalog. Belay takes an amendment, asks each witness for a verdict, has an independent reviewer audit the instruments, and gives one page to a human for the ruling.

## Four questions

Crux asks four questions about each claim. They are different questions on purpose.

| Question | Answered by | Cost | When to ask | Default |
| --- | --- | --- | --- | --- |
| **existence** | a form check | free | each run | calculated each time |
| **verdict** | an adapter or judge | free, or expensive | each review, subject to triage for inferential witnesses | **asked** |
| **standing** | an auditor | always expensive | instrument or claim text change | audited in scope |
| **coverage** | an auditor | always expensive | claim text or witness set change | audited in scope |

A [full review](#full-review) asks all four questions for each claim. A review by scope uses the [scope](checks.md#scope) for the audit and triage for inferential verdicts.

## Canvass

The tool adapters answer the computational witnesses. The judge uses triage to select inferential witnesses for a verdict when the review can rely on the base revision.

> [!CLAIMS]
>
> ### Complete
>
> A canvass accounts for each witness in the index. It reports a verdict for each witness that it asks. It reports _unaffected_ for each witness that triage excludes.
>
> ### Silence is a result
>
> A witness is silent if the canvass asks it and no source gives a result. The canvass reports the witness as silent.

A canvass asks, and it does not execute. Belay runs the sources that `.belay/witnesses.toml` names, and the adapters read their reports.

### Adapters

An adapter changes the report of one tool into verdicts for the witnesses that crux indexed. Adapters are in belay, never in the core. The join uses a handle that the tool reports and that the extent of the witness contains.

| Rung      | Handle              | The extent of the witness contains     |
| --------- | ------------------- | -------------------------------------- |
| type      | the full project    | a type declaration                     |
| test      | file and line range | the test that the runner ran           |
| lint rule | the rule id         | the configuration line that enables it |
| prose     | file and line range | nothing to join — the judge answers    |

> [!CLAIMS]
>
> #### Witnesses, not files
>
> An adapter reports `(witness, verdict)` pairs. It never reports a verdict for a file.
>
> #### The judge gets the rest
>
> The judge answers each witness that the canvass asks and that has no tool source. An adapter identifies the witnesses that its source is responsible for even if the report is missing.
>
> #### Type join
>
> If the project compiles, each witness whose extent contains a type declaration affirms. If it does not compile, each of them denies.
>
> #### Test join
>
> A test result belongs to the witness whose extent contains its line. A failure denies. All passed affirms. A skip with no failure is silent.
>
> #### Lint join
>
> A lint rule that ran and reported nothing affirms. A report of the rule denies.
>
> #### Ran, or silent
>
> An adapter reports whether the instrument ran and what it reported. A computational witness is silent if its source gives no result for it. The readout keeps that verdict if a judge also assesses the witness.
>
> #### Over-attribution
>
> When an adapter cannot tell which witness a result belongs to, it gives the result to each witness that can own it. It never gives a result to none.

**A tool that runs on a file does not give a verdict for that file.** A linter and a type checker run on each file. If that were a verdict, they would report on each inline witness, and each witness would affirm when the project compiled. Thus a type adapter reports only on witnesses whose extent contains a type declaration. Adapters know the language, so they make this decision.

**The type join over-attributes.** A type error occurs where the subject breaks the type, not in the extent of the type. Thus no error joins to one witness. A failed type check stops the work in any case.

**A lint rule can affirm when the linter confirms that it ran the rule and found no violation.** If a tool stops before it reports a result for a witness, that witness stays silent. The readout shows any assessment from a judge separately.

> **Over-attribution is permitted. Under-attribution is not.** A false red costs a builder some minutes. A false green is the failure that crux exists to prevent.

## Verdict

| Verdict | Colour | Meaning |
| --- | --- | --- |
| **affirms** | green | The result agrees with the claim for the revision under review. |
| **silent** | yellow | The canvass asked the witness and received no result. |
| **denies** | red | The witness finds a failure of the claim in the revision under review. |

**Triage is one pass.** The judge reads the diff and the _Valid when_ line of each inferential witness. It asks each witness that the diff can affect. This includes witnesses whose instrument or claim text changes. It marks a witness as _unaffected_ only if it can rule out an effect. The label describes the scope of this review.

For a merge review, the base revision is the current tip of the target branch. The revision under review is the [merge candidate](../CONTEXT.md#words). The diff compares these two inputs. The judge reads the candidate to answer the witnesses it selects.

> [!CLAIMS]
>
> ### Merge candidate review
>
> A merge review calculates scope from the current tip of the target branch and the merge candidate. The review asks witnesses about the merge candidate.
>
> ### Triage by the reviewer
>
> Belay gives the triage to the reviewer. The builder never does a triage.
>
> ### Triage shown
>
> The readout shows _unaffected_ in the triage field. It marks that witness's verdict field as outside the current review.
>
> ### Too large to triage
>
> If the judge cannot triage the diff, the canvass asks each inferential witness. It reports any witness that gives no result as silent.
>
> ### No triage for tools
>
> A computational witness never gets a triage. Each canvass asks it.
>
> ### Prose triage
>
> When a diff changes prose in a catalog file, the judge asks if the change adds a promise or changes what a claim means. If it does, the work goes back to the builder.

**Why the merge candidate.** A change on the target branch can affect the result even if the proposed branch stays the same. The merge candidate includes both changes.

**Why the reviewer.** _Unaffected_ is how a builder can avoid a witness ([Separation](#separation)).

**Why each result shows.** The operator can see which witnesses the review left out. If the operator finds a possible effect, the canvass asks that witness for a verdict on the candidate.

**Why tools are not triaged.** To ask a computational witness is cheaper than to decide if you must ask it.

**Why prose is triaged.** Prose never promises ([Prose](catalog.md#prose)), and crux cannot read meaning to check that. Prose is out of the audit scope ([Prose reopens nothing](checks.md#prose-reopens-nothing)), so this question is the only check on it. It costs one question for each diff that touches prose.

> [!NOTE] **Open: how frequently the triage is wrong.** This blocks nothing. A wrong _unaffected_ is quiet, and the readout only makes it visible. Record each one that you find. If it occurs again, add a mechanical minimum under the triage.

### Full review

Start with a full review when you adopt an existing catalog. Ask every witness for a verdict on the revision under review. Audit the standing of every witness and the coverage of every claim. Mark each standing and coverage as _unaudited_ until the auditor examines it.

The team establishes the [catalog condition](catalog.md#condition) with a full review and preserves it at each merge. This process lets the team rely on the base for review by scope. If the team cannot rely on the base, do a full review of the candidate. Crux calculates scope from repository contents on each run.

### Resolve silence

Resolve silent results on the merge candidate. You can rerun the check or obtain equivalent evidence for the part of the claim that it covers. You can also narrow the claim to what the evidence supports. Check the revised candidate after a claim change. Keep the silent verdict visible when the ruling uses other evidence.

If the team merges with an unresolved result, it makes an exception to the [catalog condition](catalog.md#condition). A later stateless review can establish the condition again with a full review. Each new affirmation requires evidence from the revision under review.

## Audit

To audit is to read the instruments and set their standings, and then set the coverage of their claims. In a review by scope, Crux identifies which witnesses need a standing audit and which claims need a coverage audit ([Scope](checks.md#scope)).

### Standing

| Standing | Meaning |
| --- | --- |
| **sound** | An auditor read the instrument, and it supports this claim. |
| **unsound** | It does not support this claim. Remove the slug from its `@attests`, repair it, or delete it. |
| **unaudited** | Nobody has read it against this claim. |

The auditor examines three things for each standing:

- **Does it support the claim?** This is the usual question.
- **Is its contract its own?** Nothing that it asserts comes from the subject ([Stated contract](witnesses.md#stated-contract)).
- **What does the instrument depend on?** Name each shared helper or type utility, and decide if it is stable enough to trust.

**Sound does not mean sufficient.** A sound witness supports its claim, but it can reach only part of the claim. Coverage asks about the remaining part.

> [!CLAIMS]
>
> #### Unsound alone
>
> An agent can set _unsound_ with no confirmation.
>
> #### Sound is proposed
>
> An agent only proposes _sound_. The readout shows it as proposed until a human confirms it.

To find a bad witness needs no authority. To say that a witness is good enough needs authority.

### Coverage

> **Coverage is if the witnesses of a claim uphold it together. If each witness is sound, the claim is not necessarily covered.**

| Coverage | Meaning |
| --- | --- |
| **covered** | An auditor read the witnesses together, and they reach the full claim. |
| **under-covered** | No witness reaches part of the claim. Add a witness, or make the claim smaller. |
| **unaudited** | Nobody has read the witnesses together. |

> [!CLAIMS]
>
> #### Under-covered alone
>
> An agent can set _under-covered_ with no confirmation.
>
> #### Covered is proposed
>
> An agent only proposes _covered_. The readout shows it as proposed until a human confirms it.

Coverage has no mechanical form, and it will never have one. Check a claim whose witnesses are all prohibitions first ([Polarity](witnesses.md#polarity)). **If a witness reaches more than its claim, the claim is too small.** Repair the claim.

> [!NOTE] **Under watch: exactly-once language hid a commit point.** A claim promised a maximum of one send for each local date, and each witness affirmed it. An audit asked what is true between the send and the write that records it. They share no transaction, and the send has no idempotency key. A send that succeeds before a failed write looks the same as a send that never occurred. The repair was to make the claim smaller. Seen once, in one external side effect. It is a reviewer runbook step.

### Reading

- **Coverage makes the reading larger, not the scope.** To set the coverage of a claim again, the auditor reads each of its witnesses, changed or not. It sets standings only on the witnesses in scope.
- **Review by scope relies on the base.** The readout shows standings and coverage from the current audit. A [full review](#full-review) also audits the unchanged witnesses and claims.
- **One pass is not always sufficient.** A repair changes an instrument, and that instrument is in scope again. Plan for two rounds.
- **Do not add a `last audited` record.** A date cannot tell if the instrument changed.
- **The accepted blind spot.** The dependencies of an instrument, for example a shared test helper or a type utility, are outside its extent. A dependency can change its meaning, or do nothing, and the instrument does not change. The auditor names these dependencies when it sets a standing. The reviewer sees a diff to one of them. Crux does not track them. An import graph cannot separate the dependencies of the instrument from the dependencies of the subject, and to audit again after each subject change is what [Subject and instrument](witnesses.md#subject-and-instrument) forbids.

> [!NOTE] **Under watch: a mechanism that nothing observed.** A fix added a per-attempt identifier: a migration, a unique index, and a generated value. No witness named it. A constant string in place of the generated value passed all twenty-three tests. The audit goes from claims to witnesses. Nothing goes in the other direction to ask _what here is load-bearing and not observed_. Seen once, in one amendment with three cases. It is a reviewer runbook step. If it occurs again, make it a step in the model.

## Separation

The canvass asks the subject. The audit asks the instrument. A builder that writes its own witness sets its own measure of success. Thus the canvass alone has no value. A builder that does the triage of its own inferential witnesses also selects which witnesses somebody asks.

The first real build passed each test and the repository gate. Then an independent audit set six claims to red.

> **Somebody who did not build applies the gate.**

## Readout

The readout has one block for each claim. The claim and its coverage are first. Then there is one line for each witness. A dash marks a field outside the current review.

```
catalog/token.md#unguessable                                                    covered (proposed)
  Witness                            Observation           Triage       Verdict  Standing
  token.test.ts:14                    web crypto bytes      —            affirms  sound
  vite.config.ts:31                   no Math.random        —            affirms  sound

catalog/report.md#reads-at-a-glance                                             —
  witnesses/report-legibility.md:1   the summary view      unaffected   —        —

catalog/checkout.md#never-charges-an-expired-cart                               unaudited
  src/api/checkout.ts:12              expiry before charge  —            affirms  unaudited
```

The third block is an inline witness. The diff changed the handler, so the judge asked the witness again. The edit also changed the instrument, so the standing waits for the audit.

| Failure | Question | Found by | Result |
| --- | --- | --- | --- |
| no witness attests the claim — **unattested** | existence | form check | red — stop |
| a witness **denies** | verdict | the canvass | red — stop |
| a witness is **unsound** | standing | the audit | red — stop |
| the claim is **under-covered** | coverage | the audit | red — stop |
| the prose triage finds a promise | verdict | the judge | red — stop |
| a witness is **silent** | verdict | the canvass | yellow — [resolve for the current candidate](#resolve-silence) |
| a standing is unaudited, or proposed and not confirmed | standing | the audit | yellow — the ruling |
| coverage is unaudited, or proposed and not confirmed | coverage | the audit | yellow — the ruling |

> [!CLAIMS]
>
> ### Catalog order
>
> The readout lists the claims in catalog order, never by rung or by colour.
>
> ### Red stops
>
> Belay gives no readout that has a red item to the operator. The work goes back to the builder.
>
> ### In the pull request
>
> Belay posts each readout as a pull request comment. The comment identifies the base revision and the repository tree of the merge candidate.
>
> ### Void when stale
>
> A change to the base revision or the tree of the merge candidate makes the readout void. Belay marks it void. It calculates scope again and reviews the new merge candidate.
>
> ### Not committed
>
> The machine form of a readout is a build artifact. Belay never commits it.

The operator gets the amendment and the readout together. The amendment tells what somebody wanted. The readout tells what the witnesses say. The amendment goes in the pull request description.

## Belay

Belay takes an amendment and makes a pull request that is cheap to rule on.

1. A human operator gives belay an amendment.
2. Belay tells a **builder** to implement it.
3. **At any time, the builder can escalate.** It tells the proposed change to the amendment, and it stops. The operator accepts or refuses the change, and the build continues.
4. Belay tells a **reviewer** to canvass and to audit. The result is the readout.
5. Belay gives the amendment and the readout to the operator for the ruling.

> [!CLAIMS]
>
> ### Escalation stops the build
>
> When the builder escalates, belay stops the build until the operator accepts or refuses the proposed change.
>
> ### Handoff when green
>
> Belay starts the reviewer only when each computational witness in the canvass of the builder affirms.
>
> ### New reviewer each cycle
>
> Belay starts a new reviewer for each cycle, with no context from the last cycle.
>
> ### Cycle budget
>
> Belay stops the loop when the cycle budget is spent, and gives the last readout to the operator.
>
> ### Restart
>
> After a restart, the supervisor calculates scope and obtains results for the current base revision and merge candidate.

**Green is a handoff. It does not mean that the work is done.** Before the handoff, the builder breaks each witness that can deny, and makes sure that it denies. A witness that has never denied has not been tested.

**The supervisor holds a loop and no facts.** A reviewer with context from the last cycle has already heard the arguments of the builder.

If a builder escalates on each claim, it got fog, not an amendment ([Fog](practice.md#fog)).

**What the human decides.** The human decides if the catalog contains the correct claims. The human resolves [silent verdicts](#resolve-silence) and decides if the proposed standings and coverage are sufficient for the merge candidate.
