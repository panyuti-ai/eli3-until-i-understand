# eli3-until-i-understand 🍼

**ELI3 until I understand** — not just simpler words, but explaining until the logic actually clicks.

## Wait, isn't ELI5 already a thing?

Yes. And it's great at one thing: turning hard words into easy words.

But here's what I kept running into as a developer:

> I could read every sentence of the ELI5 explanation.
> I still didn't understand *why* any of it worked.

That's the gap. **Readable is not the same as understandable.**

ELI5 swaps the vocabulary, but it often skips the **chain of reasons**. Without that chain, you just memorize a sentence. You don't understand anything.

## Why a developer still needs ELI3

Being a developer doesn't mean you know every field. Every week there's a new thing to learn: WebGPU, Docker, vector databases, CRDTs, zero-knowledge proofs...

When you step into a new field, you're a beginner again. Here's what usually goes wrong with ELI5 at that point:

1. **It explains *what*, not *why*.** You learn the definition, but not the problem it was born to solve.
2. **It skips prerequisite concepts.** It assumes you already know the background, and that hidden gap is exactly where you get stuck.
3. **It keeps switching analogies.** Pizza in one paragraph, highways in the next. Your brain has to rebuild the picture every time.
4. **It stops after one answer.** You still don't get it, but the explanation is "done."

As developers, we don't just want to *repeat* the explanation. We want to be able to **reason with it**: make decisions, debug, and know when to use a tool and when not to. That needs the logic, not just the vocabulary.

## The ELI3 rules

ELI3 is "even younger than five" — the explanation is allowed to slow down, go back, and fill in the basics without being embarrassed about it.

1. **Problem first.** What pain existed before this thing?
2. **Where the old way got stuck.** Why couldn't the existing solution handle it?
3. **Then the new thing, and why it's built this way.** How does it fix exactly that pain, and why this design instead of the obvious alternative?
4. **With vs without.** What actually goes wrong without it? What changes with it? And when don't you need it at all?
5. **Prerequisites first.** If a concept is needed to understand the next step, explain it *before* that step.
6. **One analogy, all the way through.** Pick one picture and stick with it.
7. **Until I understand.** If it still doesn't click, keep going. Don't stop at "done."

## Install

`/eli3` is a [Claude Code](https://claude.com/claude-code) plugin.

**In the Claude app:** go to Plugins → Add → Add marketplace, paste `panyuti-ai/eli3-until-i-understand`, sync, then install **eli3**.

**In the Claude Code terminal:**

```
/plugin install eli3 --marketplace panyuti-ai/eli3-until-i-understand
```

To update later, sync the marketplace again (or run `/plugin marketplace update eli3-until-i-understand`).

**Manual install (no plugin):** copy the `skills/eli3` folder into `~/.claude/skills/`.

## Usage

```
/eli3 Docker
```

If another plugin also has an `eli3` command, use the full name: `/eli3:eli3 Docker`.

Claude walks you through prerequisites → the problem → where the old way got stuck → the new thing and why it's built that way → what happens with vs without it, using one analogy the whole way. At the end it asks which step didn't click. Point at one, and it re-explains just that step until it does.
