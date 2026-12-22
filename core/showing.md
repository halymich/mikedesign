# Showing

The failure this prevents: a finished surface the user has never seen. Verification is evidence
for you. Showing is evidence for them. Passing a linter proves the design broke no rule, which is
not the same as the design being right, and only one person in this conversation can tell you
which it is.

## The rule

Never describe work instead of showing it. Never ask the user to run a command to see their own
design. Never claim a rung of the ladder was impossible without having tried it.

A report that says "the hero now uses the accent colour at 72px" has told the user nothing they
can judge. A link they can open has told them everything.

Each principle in this file is a pair, read the way "How to read the principles" in
[../SKILL.md](../SKILL.md) describes.

## Show the words in place

Structure and words are shown together, never one then the other. A mockup with lorem ipsum or
a copy deck with no layout asks the owner to imagine the half you left out. Every showing uses
real draft words in place. The owner judges wording from one list of new or changed lines, in the
message that asks to release.

**Opposite:** show it early, while it is cheap to change. **Where each wins:** early showings may
be rough in polish, never in the words that carry the claim or the action.

## The ladder

Climb down only when the rung above genuinely does not apply. Check the tool exists before
reaching for it, and fall to the next rung quietly rather than erroring at the user.

**1. The real project, running.** If the project has a dev server, start it and hand over the URL.
In Claude Code, write `.claude/launch.json` if it is missing; in Codex, start the server and open the URL in the browser tool. Reviewing the actual thing beats reviewing a copy of
it, because the copy cannot show you a CSS conflict, a font that failed to load, or the way the
nav behaves at 900px.

**2. A published artifact.** For work not yet wired into a project: the three `system` concepts, an
`illustrate` drawing, a copy before-and-after from mikecopy. Self-contained HTML on a private page (a Claude Artifact in Claude Code; in Codex, a preview deploy or
any private link the project already uses), which means it opens on a phone, which means the user can look at a mobile layout on a mobile.

**3. The simulator or emulator**, for native targets. Open the live panel before you build, not
after, so the user watches it come up rather than waiting for a screenshot.

**4. A rendered file**, sent to the user to view, where a live page would be dishonest. Store
panels are the case that matters: they must be exact pixel sizes, and a browser that reflows them
is showing something the store will never display.

**5. Screenshots in the reply.** Last resort. The report says which rungs you tried and why they
did not work, so "here are some images" never quietly becomes the default.

**Opposite:** the fastest thing to hand over. **Where each wins:** the highest rung that applies
wins, even when a lower one is quicker. A lower rung wins only when the higher one would show
something untrue, like a browser reflowing a store panel that must be exact.

## The hand-off

When you show work, give, in this order:

1. A link you have opened yourself, with any login it needs.
2. One line on what the owner is looking at.
3. Before and after, where something existed, at the same viewport.
4. The two or three decisions worth judging, each with your recommendation, and which one you are
   least sure about. "Everything look OK?" gets "yes" and teaches you nothing.
5. What is not finished or not real.

Before showing built work, put it beside the approved mockup at the same widths. Every difference
is fixed or named. When you ask a question, use the structured question feature with options that
mean something. Write the answer into `.mikedesign/brief-<surface>.md`: a correction you did not
record is a correction you will need again.

## Where the design stops are

- **New direction:** the directions are shown and chosen before building. On a product screen the
  grey prototype comes first (see [behaviour.md](behaviour.md)). The finished result is shown once,
  together with the release question.
- **Inside an approved direction:** no design stop. The release question is where the owner sees
  it. Fixes to something clearly broken follow the owner's release rules.
- **Mechanical change the user specified:** make it and move on.
- **Once a plan is approved,** run all of it.

**Opposite:** show, then stop. **Where each wins:** a stop wins where a design direction is still
open. Momentum wins on everything inside a decision already made.
**Always wins:** the behaviour gate on a new product direction.

## When there is nobody to ask

Scheduled runs, headless runs, and any context without an interactive channel. Interactive questions
cannot work there.

**Always wins:** never fabricate the approval. Build to the brief, publish the artifact anyway, and lead the report
with the fact that this was not reviewed, followed by the link. That way the gate becomes a
message waiting for the user rather than a step that silently did not happen. This mirrors what
`brief.mjs` already does with unanswered fields: the record shows what was decided without a human.

One field cannot be filled this way. On a product screen with no `convention-source` answer on
record, `brief.mjs` refuses an assumption, so stop before building and leave the question waiting
for the owner, with the tools you found as the options.

## Design answers are not release approval

Choosing a direction or approving a prototype never authorizes a release. The release question
follows the owner's own rules, and the finished result is shown with it rather than in a separate
stop before it. **Always wins.**
