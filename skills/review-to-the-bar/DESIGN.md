# The design packet, before any code

Reference for step 1 of the process in the README, for step 3 of
[`SKILL.md`](SKILL.md), and for the developer-experience lens in
[`LENSES.md`](LENSES.md). Before building a feature, the author agrees its
usage with the reviewer. Changing a design costs minutes here and days after
the code exists.

## What the reviewer sees

Only the developer's view, nothing else:

- **Every line the app writes**, as it would sit in a real app, with its line
  count. A function the app has to supply (a screen, a transport, a callback)
  is written out too, or counted, never only named.
- **Where each line goes** in that app: the file or place by name ("once, when
  the app opens, in the module that creates its services"; "in the handler for
  incoming `openid4vp://` links").
- **What the person sees**, in one sentence, when the code runs.

The reviewer says yes, or what to change. Show the changed usage again after
each change, and build nothing until the yes. The packet below is the author's
working: it goes with the PR for the code review to check against, and the
reviewer reads it only if they want to.

## The packet

One page, in this order. Write the usage first: the shape follows from it.

1. **The problem.** One paragraph: what the feature is for, and the constraints
   that make its shape less than obvious (callers that cannot break, a spec it
   must follow, types it must work with).
2. **The usage.** What a developer reads (the README or quickstart section) and
   the sample-app code they write, for each kind of developer, with its line
   count. This is the measurement in `BAR.md` §1, made before the code instead
   of after.
3. **The shape.** The public signatures, as a stub that compiles against the
   usage: types, functions, what they return, how they fail. Say what it hides
   from the caller, and what it deliberately does not do.
4. **The design questions**, answered.
5. **Tradeoffs.** One line each: "we accept this in exchange for that".
6. **Questions for the reviewer.** What the author wants decided, as questions.

The agreed usage goes at the top of the PR, and the review measures the change
against it.

## The design questions

Correct code can still have the wrong design, so these come before the details.
The author answers them in the packet; the review answers them again from the
code. Each answer cites the line that shows it.

Read the repository's rules first: `AGENTS.md`, `CLAUDE.md` and the files they
point to ([`SKILL.md`](SKILL.md), "The bar"). Check each answer, and each
earlier decision, against them, and quote the rule that applies. Being agreed
earlier does not excuse a breach: take the rule and the decision to whoever
decides the shape.

1. **Reuse.** Name the thing the change adds, in the spec's own words if there
   is a spec. Which existing type is it, or is it made of? List which of that
   type's operations (create, parse, verify, filter) already work on it.
2. **Ownership.** Which one module should create, parse and verify it? When a
   caller builds the format, or repeats logic the library already has (even
   privately), the owner is wrong, even if the output is right.
3. **Alternative.** Set earlier decisions aside. What is one other real shape,
   starting from the answers to 1 and 2? Compare what each makes the caller
   write and know. If only one shape is possible, say what rules out the rest.
4. **Whole flow.** Follow one value through every PR in the stack: created,
   shown to the person if they approve it, sent, parsed, verified. Name any
   step that is missing, or that repeats another step's work.
5. **Stability.** Is the spec settled enough for this public API? List its open
   issues, and where it and its reference implementation disagree. Keep what
   may still change out of the core API.

In someone else's repository, take answers 1 to 3 to the maintainer before
building. Approval of where the code goes, or how it is split, is not approval
of its shape.

## Agree on the design before splitting

A split turns the current design into separate PRs, where a wrong shape is
harder to see and costs more to change. Unrelated changes can be split at any
time. To split one feature:

1. **Settle the design questions for the whole feature**, with whoever decides
   the shape. An open question about the shape comes before the split.
2. **Split along the owners from question 2.** Each PR delivers a complete piece
   that can be tested on its own. Keep creating, parsing and verifying a format
   together, or agree on the API for all three before the first PR.
3. **Check a foundation PR against real code that will use it**, such as a draft
   of the next PR. Count everything that code has to write (`BAR.md` §1).

## Red flags

Screen the shape for these. Each is a reason to change it before code exists,
and a finding when it shows up in a PR.

- **Several calls for one job.** The caller has to coordinate more than one
  call, or several places, to do one thing, and leaving one out is not refused.
  Make it one call, or have the library refuse when a part is missing.
- **Everything in one call.** The opposite failure: a call that fetches,
  checks, asks the person and sends, so the developer cannot see or replace
  any step. Prefer a few named steps, one line each, in the order they happen,
  where each step's output can only come from the step before.
- **Code the docs name but do not show.** The usage calls a function the app
  must write (`showConsentScreen`, `sendToVerifier`) and the docs only name it.
  Its lines count; ship a default, or show it.
- **Several generic hooks for one feature.** Hooks that only make sense
  together, with one feature using them, spread its rules across every caller
  and the code that combines them. Let the caller say what it wants in one
  place, and let the owner build it.
- **Options that expose the inside.** Parameters that select internal stages or
  implementation choices the caller should not have to understand.
- **Two ways to do one thing.** Callers copy whichever they find first, so both
  keep spreading. Keep one.
- **Internals a caller can reach.** If an internal type or function can be
  imported, it becomes part of the API. Make it unreachable from outside.
- **Wire formats in the public API.** Protocol or storage types handed to the
  caller. Parse them into the library's own types behind the interface.
- **The same rule in two places.** One decision, such as a format or a
  validation, written in more than one module, so changing it needs edits in
  each. Give it one owner.
- **Lists kept in step by hand.** The same items listed in two places, so
  adding one means editing both. Derive one from the other, or make the build
  fail when they disagree.
- **Layers that only forward.** A function that passes its arguments to another
  of the same shape and adds nothing. Remove it.
