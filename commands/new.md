# new

Build a surface that does not exist yet, against the system that does.

## 1. Foundation

Read `.mikedesign/DESIGN.md`. Build inside it: this command executes a committed visual world, it
does not invent a new one. If the surface genuinely needs a different world, that is a `system`
conversation with the user, not a decision to make quietly here.

**If there is no DESIGN.md**, do not block. Establish the minimum this one surface needs
(typeface, palette, spacing, one motion idea), record the entire foundation as assumptions via
`brief.mjs`, and build. Offer `system` afterwards. A user asking for a pricing page should get a
pricing page, not a form.

## 2. Brief

Load [../core/joint-brief.md](../core/joint-brief.md) and [../core/bar.md](../core/bar.md). The
interview covers the layout and its words together and is run by the `grilling` skill. The record
is a joint brief:

```
node $S/brief.mjs init <project-root> <surface> --type <persuade|operate|read> --fields joint
node $S/brief.mjs check <project-root>/.mikedesign/brief-<surface>.md
```

Choose the references and write the principle taken from each into the brief's `bar` field before
any structure is drawn.

Surface type is not inherited from the project. A docs page inside a marketing site is `read`.
Get it right, because it sets the word budgets and half of what "good" means here.

## 3. Stay inside the agreed scope

`DESIGN.md` lists the target's `components` and its `deferred` set. Build from the first. If the
surface genuinely needs something in `deferred`, or something on neither list, decide, add it to
`components` so the next surface inherits it, and say so. **Ask when it changes the direction or
adds a dependency.**

Quietly widening the system is how a scoped system becomes an unscoped one, one surface at a
time. The scope was a decision the user made about what they are paying to maintain, so every
addition is reported.

## 4. Behaviour, on a product screen

For an `operate` surface whose behaviour has not been approved yet, load
[../core/behaviour.md](../core/behaviour.md), build the grey prototype from `convention-source`,
and hold the behaviour gate before any styling, and before the structure and strings below:
the wording of a screen cannot be approved before it is settled what the screen does. A new screen inside an approved model skips the
gate but still builds to that model: the same states, the same undo, the same keys. Record the
model in the brief's `behaviour-model` field.

## 5. Structure before style

Decide what the surface must do, in order, before opening a stylesheet. What does the visitor
need to understand, in what sequence, to take the one action. Write that sequence down. Then let
the content decide the structure, rather than reaching for the section stack that fits any
product and therefore describes none.

Sections earn their place by carrying something the sequence needs. A section that exists
because pages usually have one is the definition of the thing this skill prevents.

Draw the string inventory in the same artifact as the sequence: every piece of text, the job it
does, and the result of the deletion test.

**On a new direction, or an important new page or screen such as a homepage or paywall,** build
three directions on this sequence and let the owner choose before building, per
[../core/bar.md](../core/bar.md). A page inside an already-approved direction has no design stop.

## 6. Build

Load [../core/craft-floor.md](../core/craft-floor.md) and the matching platform file, plus
[../core/ui.md](../core/ui.md) when the surface is `operate` on web or native. Hand the surviving
strings to mikecopy (see "Words" in `SKILL.md`). Build the
whole surface: real copy, real states, responsive, keyboard reachable, empty and error cases
handled. A surface that only works with placeholder content is not finished.

Text stays under budget by showing instead of telling. When a section needs more words than it
has, that is usually the signal it should be a mockup, a diagram or a demonstration. Reach for
`illustrate`.

## 7. Verify

Render, collect, lint, measure if it is product UI, run the behaviour check and walkthrough in
[../core/behaviour.md](../core/behaviour.md) if it is product UI, screenshot desktop and mobile,
read the screenshots, and compare the result to each reference per [../core/bar.md](../core/bar.md):
principle by principle, listing the gaps and the reason each one stays. Fix everything one
round shows, confirm with at most one more round, then stop. Open-ended self-review costs the
user money and finds less than one careful look.

## 8. Review it, then show it

Verification proved the surface broke no rule. It cannot tell you the surface is any good. Run the
second review in [../core/review.md](../core/review.md), fix what it finds, then hand over
something the user can open and click, per [../core/showing.md](../core/showing.md): the real
project running if it has a dev server, otherwise a published artifact, desktop and mobile both.
Report as `SKILL.md` says.
