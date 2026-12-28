# Lygometry Map

A Claude plugin that helps Claude catch its own contradictions on long work.

**Lygometry** means measuring what you know you don't know. Amin Toufani coined the term. Here it means writing down what a project rests on and what nobody has established yet, so Claude doesn't build on a guess without saying so.

On a long project, each piece Claude writes can look right while the whole stops agreeing with itself. The pricing page says customers can cancel at any time, and three screens later the checkout only sells annual contracts. Usually you're the one who notices.

This plugin has Claude keep a map of the work in one Markdown file, `lygometry-map.md`. The map holds:

- **Claims:** the statements everything else rests on, each marked as sourced, designed, assumed or unknown
- **Connections:** which claims justify, require or contradict each other
- **Unknowns:** what nobody has established yet, which claims that blocks, and how to find out

Claude reads the map before it starts, checks its work against it as it goes, fixes the contradictions it finds, and updates the map afterwards. When a fix is your decision, it tells you which two claims collide and recommends one. You can open the file, disagree with it and change it.

## Install

**Claude app and Cowork**

1. Open [Plugins](https://claude.ai/customize/plugins).
2. Select **Add**, then **Add marketplace**, and enter `Serj-Sxhx/understanding-map`.
3. Add **Lygometry Map** from the list.

On Team and Enterprise plans, an Owner decides whether members can add their own plugins.

**Claude Code**

```bash
claude plugin marketplace add Serj-Sxhx/understanding-map
claude plugin install lygometry-map@serj-sxhx
```

The plugin was first published as `understanding-map`, and the repository keeps that address.

## Use

Ask for it when you start something long:

> Build a lygometry map for this project, then keep checking your work against it.

In Claude Code you can also run `/lygometry-map:lygometry-map`.

Claude may also start it without being asked when the work fits. To make sure it runs every time, add this line to your project's instructions, or to `CLAUDE.md` in Claude Code:

> Use the lygometry-map skill at the start of work and check against the map before delivering.

## Where the map is kept

| Where you use Claude | Where the map goes |
|---|---|
| Claude Code | Your project folder |
| Cowork | The folder you connected |
| Claude app | Project memory if Claude can write to it; otherwise Claude gives you the file to add to your project |

If you tell Claude to keep it somewhere else, it does.

The map can contain private details about your work. Read it before you commit or share it.

## Limits

Claude does the checking by reading, so it can still miss things. Where a project has code, the skill tells Claude to turn claims into tests, because a test fails whether or not Claude notices.

The plugin is instructions only. It runs no code, connects to no services and collects no data.

## Credit

By Serj Hunt. The treatment of unknowns draws on lygometry, a term coined by Amin Toufani. Serj has [written about it here](https://ruliad.substack.com/p/lygometry-how-measuring-what-you).

[MIT license](LICENSE)
