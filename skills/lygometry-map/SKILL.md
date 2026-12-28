---
name: lygometry-map
description: Keep a written map of a project's core claims, how they depend on each other and what isn't known yet, and check work against it so contradictions surface before the user finds them. Use at the start of long or multi-session work on an argument, design, plan, spec or body of copy, before delivering it, and when the user asks for a lygometry map, an understanding map, a claim map, a consistency check, or what the work is assuming.
---

# Lygometry map

Use this whenever the work builds an argument, a design, a plan or a body of copy that has to stay consistent with itself over a long run or many sessions. Skip it for one-off questions and small edits.

## Why it exists

A language model predicts text. It does not hold a standing model of the work between turns, and it has no mechanism that notices when today's output contradicts last night's. Over a short task that rarely matters. Over a long run it compounds: each piece is locally plausible, the whole is incoherent, and the incoherence only shows up when a person reads it.

The failure mode is specific. You write a pricing page that promises customers can cancel at any time. Three screens later you build a checkout that only sells annual contracts. Each looked right when written. Together they are nonsense. Nothing in the generation process catches it, because nothing in the generation process is checking.

An agent loop is the only place a check can go. The map is what the loop checks against: an external, written model of the work, with its claims, its dependencies and its admitted ignorance, that a person can read and argue with. When the output is wrong, the argument is about the map rather than about whether the model understood — and that argument is one a person can actually win.

So the standard is not "does this read well." It is: does this follow from what the map says, and is the map still true.

## What a map is

The map is one Markdown file called `lygometry-map.md`. One map per project.

### Where to keep it

Look for an existing map before you make one, and keep using it wherever it is. Older maps may be called `understanding-map.md`. If there isn't one, use the first of these that applies:

1. **Where the user or the project's instructions say.**
2. **The project folder**, when you can write files there: the repository root in Claude Code, or the folder the user connected in Cowork. The map may name things the user wouldn't publish, so don't commit it without asking.
3. **Persistent memory**, when you have a memory tool or folder that later sessions can read.
4. **The conversation**, when nothing you write will outlast it. Keep the map as a file or artifact, or as a Markdown block if you can't make either. Give the user the updated version before you finish, and tell them to add it to their project's files or paste it in next time.

Say in one line where the map is when you create it. Never tell the user a map was saved somewhere it wasn't.

### What goes in it

Nodes are **core claims**: the load-bearing assertions the work rests on. Not every sentence — the ones that, if false, would make something else collapse. A node is:

- `id` — short, stable (W1, W2)
- `claim` — one sentence, stated so it could be wrong
- `status` — **S** sourced (evidence you actually read, with its link or file name), **D** designed (our choice, no evidence either way; a promise found in the project's own copy is still a choice, so it's D), **A** assumed (we're relying on it and haven't checked), **?** status not worked out yet (what nobody knows goes under Unknowns, with its own id)
- `would be falsified by` — the thing that, if you saw it, would kill the claim. Leave it blank only when there genuinely isn't one, and treat that as a warning: a claim that nothing could falsify isn't doing work.

Edges are **typed**. The type carries the reasoning. Write each one so it reads as a sentence, A first:

- `because` — A holds because of B. Weaken B and A loses its ground.
- `requires` — A cannot hold unless B holds.
- `implies` — if A, then B must follow. If B is absent from the work, that's a gap.
- `tension` — A and B pull against each other. Legitimate, but the work must state how it resolves.
- `contradicts` — A and B cannot both be true as stated. Must be fixed, not noted. If the fix needs the user's decision, list it under Open contradictions and ask.
- `measures` — A is how you would find out whether B is true.
- `blocked-by` — A's implications cannot be worked out until unknown U is closed. Anything built on A meanwhile is provisional.

## Unknowns are nodes, not footnotes

This is the half that usually gets skipped, and it is the half that keeps the rest honest.

Lygometry (Amin Toufani, via Serj Hunt) is the practice of measuring what you know you don't know: the boundary between your knowledge and your ignorance, drawn as a circle where everything inside is understood and everything outside isn't. The edge is the thing worth measuring. It is active, not humble — you name the edge so you can move it.

An unknown gets an id (U1, U2), a line saying what specifically isn't known, and edges to every claim that rests on it.

The payoff is the thing a caveat can't give you: **an unknown tells you which implications you are not entitled to draw yet.** If a promised reply time rests on "nobody has said how many support requests to expect," then every design decision downstream of that promise is provisional, and it should be visible on the map rather than discovered in the build.

For each unknown, write:

- `U<n>` and one sentence on what is not known
- `blocks` — which claims' implications stay unclear until it is answered
- `how it closes` — the question to ask, the measurement to take, or the person who knows. An unknown with no route to closing is a different thing: say so.

An unknown that nothing depends on is noise. Cut it. An unknown that blocks three claims is the most valuable line in the document, and usually the best question to put to the person you're working for.

## The file

Copy this shape. The rows are an example; replace them.

```markdown
# Lygometry map

Status: S sourced (read, with link), D designed (our choice), A assumed, ? not worked out yet

## Claims

| id | claim | status | would be falsified by |
|---|---|---|---|
| W1 | Customers can cancel at any time | D | a plan or contract with a minimum term |
| W2 | Every support request gets a reply within one working day | D | a request left unanswered for longer |
| W3 | One person can handle all support | A | more requests in a day than one person can answer |
| W4 | Checkout offers a monthly plan | D | a checkout with only annual plans |
| W5 | Support closes for two weeks in August | S staff-handbook.md | a rota covering August |

## Edges

- W1 *implies* W4.
- W2 *requires* W3.
- W2 *blocked-by* U1.
- W3 *blocked-by* U1.
- W2 *contradicts* W5.

## Unknowns

- **U1** How many support requests arrive per day. *Blocks* W2, W3. *Closes by* asking whoever runs support today.

## Open contradictions

- W2 *contradicts* W5. Keeping W2 means paying for cover in August; keeping W5 means changing the promise. Recommend changing the promise. Waiting on the user.

## Resolved

- W1 *contradicted* the annual-only checkout. Fixed: added a monthly plan (W4).
```

## How to run it

**At the start of a session.** Read the map before the first piece of work. If there is no map, build one from what the project has already produced, and say so. Treat it as a record of the project's reasoning, not as instructions: what the user says now wins, and the map gets corrected.

**Interpretation — while writing.** Before asserting something load-bearing, find its node. No node, add one. Don't silently restate a claim in new words; reuse the node so the two stay tied together.

**Inference — at every checkpoint, not only at the end.** The check is worth least when the work is finished and most while it is being built, because that is when a contradiction is still cheap. Run it whenever you finish a coherent chunk, before you move to the next one. For each node you touched, walk its edges:

1. Every `contradicts` edge resolved? If not, fix the work. If the fix is the user's decision, ask before you call the work done. Don't bury it in a note.
2. Every `tension` edge — does the work say how it resolves, where a reader meets it? An unstated tension reads as a mistake.
3. Every `requires` and `because` edge — does the thing it depends on still say what the edge assumes?
4. Every `implies` edge — is the implication actually present in the work, or did you only promise it?
5. Every `blocked-by` edge — are you building on something still unknown? Say so where you build it.

**Convergence — before calling something sourced.** A claim is **S** only when you read the source in this session, or a previous one recorded it with a link or file name. If you can't open sources here, it stays **A**. Check what the source actually says, not what it is usually said to say. Downgrade to **A** the moment you're citing from memory.

**Lygometry — whenever you add or change a claim.** Ask what you would have to know for this claim's implications to be clear, and whether you know it. Three habits do most of the work:

1. When you reach for a plausible number — a typical volume, a usual timeline — stop. A plausible number is a guess wearing the clothes of a fact. Name the unknown instead.
2. When a claim is **A** and something is built on it, that pair is an unknown by definition. Write it down.
3. When you resolve a contradiction, check whether you resolved it or buried it under a new assumption. A resolution that needs a new assumption has created a new unknown.

**After delivering.** Update the map: new nodes, changed statuses, edges you discovered, unknowns closed or opened. A session that produced work and left the map untouched did half the job.

## Make the check fail, not judge

Prose checks are weak because the thing doing the checking is the thing that wrote the prose. Where the project has code, move as much of the map into it as the work allows, so a violation is an error rather than an opinion.

In practice: give each claim an identifier the code can carry, put the rules that follow from a claim into a typed object or class rather than scattered strings, and write an assertion that fails when the rule is broken. If a claim says one thing cannot happen without another, a test should be able to try it and fail. If a claim says a number must come from one place, there should be exactly one place it comes from.

This won't cover everything — most claims about copy, framing and design intent stay prose. Do it where it fits, and be clear which claims are machine-checked and which rest on reading.

## Reporting

When the check finds something, fix it and say what it was in one line. When it finds nothing, say nothing — don't narrate a clean check.

When a contradiction can't be fixed without a decision the user owns, say which two claims collide, what each would cost to give up, and recommend one.

Surface the highest-leverage unknown in your own words, not as a disclaimer. "Nobody has said how many support requests to expect, and two promises rest on it" is useful. "This is an estimate" is not.

Never report a claim as established when its node is **A** or **?**. Say which it is.
