# Checks

What the core tool, crux, calculates from repository contents. It reads the catalog and the witnesses, it reports form errors, and it names the audit scope. It runs nothing, it stores nothing, and it depends on no other tool ([Tool set](tools.md#tool-set)).

## Form errors

A machine finds each form error with no tool, no language, and no intelligence. **The person who causes a form error must be able to repair it when they cause it.**

> [!CLAIMS]
>
> ### Unattested
>
> Crux reports each claim that no witness attests.
>
> ### Orphaned
>
> Crux reports each `@attests` slug that names no claim.
>
> ### Collision
>
> Crux reports two headings with one slug in one file. A claim heading and a section heading with one slug are also a collision.
>
> ### Malformed block
>
> Crux reports a claims block whose first block after its first line is not a heading, a claim with no claim text, claim text that holds a block other than a paragraph, and a claims block before the first H2 of its file.
>
> ### Dangling link
>
> Crux reports each link, in each Markdown file that git tracks, whose path names no file that git tracks, or whose fragment names no heading in the Markdown file that it names.
>
> ### Unsupported version
>
> Crux reports each Markdown file whose `catalog` value is not a version that it can read, and it reads no claim from that file.
>
> ### Located
>
> Each form error names the file and the line of each thing that causes it.

**Crux compares text. It never reads the file system.** Each check compares one thing that crux read with a different thing that crux read. A path in a link resolves against the list of files that git tracks ([Links](catalog.md#links)).

**A collision is local to one file.** A slug holds the path of its file, so a heading slug must be unique only in its file ([Unique headings](catalog.md#unique-headings)). The first version of this file also reported two catalog files with one file name, because a slug held only the file name. A path cannot collide, so that error is deleted.

**The long form had _mixed_,** a block with both a noun and a verb directive. There is one directive now, so the error cannot occur.

## Index

The index is what crux knows about one checkout. Crux calculates it again on each run. A witness entry establishes existence only. The witness gives a verdict when a tool or judge answers it ([Verdict](readout.md#verdict)).

> [!CLAIMS]
>
> ### Claims view
>
> `crux claims` lists each claim in catalog order, under its headings, with its slug and the witnesses of each.
>
> ### Witnesses view
>
> `crux witnesses` lists each witness with its extent and its slugs.
>
> ### Machine form
>
> `crux index --json` writes the index to standard output. Each catalog file has its path and its version. Each claim has its slug, file path, line range, label, and a hash of its claim text. Each witness has its file, extent, and slugs.
>
> ### Summary
>
> `crux summary` prints a one-page account of the format, for an agent to read at the start of a session.
>
> ### Deterministic
>
> One checkout gives the same output, byte for byte, on each run.
>
> ### Read-only
>
> Crux writes no file in the repository, and it keeps no cache that changes its output.

The machine form is for adapters and for cairn ([Cairn](tools.md#cairn)). A readout is never committed ([Readout](readout.md#readout)), and neither is an index.

## Scope

> [!CLAIMS]
>
> ### Scope inputs
>
> Crux takes the tracked paths and file contents of a base revision and a target revision. The caller selects both revisions. Crux builds an index for each revision. It compares the file contents to find changes to witness extents and prose.
>
> ### Scope results
>
> Crux reports each witness and claim pair in the target that needs a standing audit. It also reports each claim in the target that needs a coverage audit.
>
> ### Claim change
>
> When claim text changes, each witness of that claim needs a standing audit for that claim.
>
> ### Instrument change
>
> A new witness needs a standing audit for each claim that it attests. A change to the text of its extent also requires a standing audit for each claim that it attests.
>
> ### Coverage change
>
> A claim in the target needs a coverage audit if the claim is new or its claim text changes. It also needs a coverage audit if a witness is added, removed, or changed for that claim.
>
> ### Prose reopens nothing
>
> A change that is only in prose puts no witness or claim in scope. Crux lists the headings whose prose changed, for the triage of the judge.
>
> ### Rename
>
> When a slug disappears and a new slug appears with the same claim text, crux reports a rename. A renamed claim is not a claim change.
>
> ### Rename in a witness
>
> Crux treats the old and new slugs as the same claim when it compares witness sets for a reported rename. An edit that only replaces the old slug with the new slug in a witness requires no standing audit or coverage audit.

A builder can add a test to a claim outside the amendment. The standing audit puts that test in front of the auditor. If the builder removes the only test for a boundary case, crux reports the claim for a coverage audit even if other tests still attest it.

**Crux detects a rename whether or not a crux command did it.** The detection needs identical claim text, after the whitespace is normalised. Thus it can miss a rename, and it cannot invent one. A missed rename is a deletion and an addition, and each witness of the claim is in scope. That is over-attribution, which is permitted ([Over-attribution](readout.md#over-attribution)). A witness that nobody updated after a rename is orphaned, and the form check finds it.

**Three edits rename a claim, and none of them opens an audit.** A label edit renames it, because the label is a name and its slug is the slug of the heading ([Claim heading](catalog.md#claim-heading)). A move to a different file renames it. A move of its file to a different directory renames it, because the path is part of the slug ([File path](catalog.md#file-path)). The cost that stays is the edit to each `@attests` and each link that cites the old slug.

**A section heading edit renames nothing.** No section heading is part of a slug. It only makes the heading links to it dangling, and the form check finds them.

**A rename and a text change in one diff are a deletion and an addition.** The scope compares the two revisions, so it sees the net change. Put a large rename in its own pull request.

### Scope as a directive

The long form had `@scope <globs>`, which named the subject of a witness. It is deleted.

**A judgment replaces its one mechanical use.** Crux used `@scope` to keep an inferential verdict when the diff touched no glob. The judge now uses triage to decide which inferential witnesses to ask ([Verdict](readout.md#verdict)). The witness prose gives the auditor a place to look.

**A manual dependency list was the wrong instrument.** The code already tells what it depends on. A list beside the code becomes incorrect in the unsafe direction: a helper that nobody listed changes, and the verdict stays green.

**The cost of the deletion.** Triage can miss an effect of the change. The readout displays each _unaffected_ result so the reviewer and operator can see which witnesses the canvass left out ([Triage shown](readout.md#triage-shown)).
