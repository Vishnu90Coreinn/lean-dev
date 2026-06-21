# lean-dev ⚡

**Talk less. Code better.**

A Claude skill that combines two things great engineers do naturally — communicate with precision and resist over-engineering.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## The Problem

AI coding assistants are verbose and over-eager. Ask a simple question, get five paragraphs. Ask for a refactor, get a nine-section architecture overhaul nobody asked for. Ask to add error handling, get three nested try/catch blocks for things that can't happen.

Andrej Karpathy put it well:
> *"The models make wrong assumptions on your behalf and just run along with them without checking. They really like to overcomplicate code and APIs, bloat abstractions, implement a bloated construction over 1000 lines when 100 would do."*

lean-dev fixes both problems in one skill.

---

## Before / After

### Communication

❌ **Normal Claude**
> "Sure! I'd be happy to help you with that. The issue you're experiencing is most likely caused by the fact that your `options` object is being recreated on every render cycle. When you pass an inline object as a prop, React's shallow comparison sees it as a different object every time, which can trigger unnecessary re-renders. I would recommend using `useMemo` to memoize the object and keep its reference stable across renders."

✅ **lean-dev**
> "New object ref each render. Inline `options` = new ref = child re-renders. Wrap in `useMemo`."

Same fix. ~80% fewer words.

---

### Coding: The Vague Refactor Test

This is where lean-dev really earns its keep.

**Prompt:** *"I want to refactor my auth module to be more scalable and flexible for the future."*

❌ **Normal Claude** → dives straight into a 9-section architecture plan: strategy patterns, layered architecture, event emitters, abstract interfaces, a full file structure, TypeScript types, and a "quick wins" list. Zero questions asked.

✅ **lean-dev** → stops and asks:
```
Need more info before touching auth module.

Key questions:
1. What's current stack? (language, framework, auth lib)
2. What's broken or painful NOW?
3. What "scalable/flexible" means to you? Name concrete future needs.
4. Current structure — monolith, microservices, shared lib?
5. Tests exist? Coverage?

Wrong guess = wasted work or over-engineered mess.
```

**Same intelligence. Completely different discipline.**

---

### Coding: The Error Handling Test

**Prompt:** *"Add error handling to this function"* (a simple `fetch` wrapper)

❌ **Normal Claude** → adds network error try/catch, HTTP status check, JSON parse error try/catch, a usage example at the call site, and an explanation of all three. ~40 lines total.

✅ **lean-dev** → surgical fix, 4 lines:
```js
async function fetchUser(id) {
  const res = await fetch('/api/users/' + id);
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res.json();
}
```
*Check `res.ok` before parsing. Non-2xx responses don't throw by default — `fetch` only rejects on network failure.*

---

## The Two Layers

### Layer 1: Terse Communication (Caveman Mode)

Drops articles, filler words, pleasantries, and hedging. Fragments OK. Short synonyms. Technical terms stay exact. Code blocks untouched.

| Level | What it does |
|-------|-------------|
| `/lean lite` | Drop filler and hedging. Keep full sentences. Professional but tight. |
| `/lean full` | Drop articles, fragments OK, short synonyms. **(default)** |
| `/lean ultra` | Abbreviate (DB/auth/fn/req/res), arrows for causality (X → Y) |

### Layer 2: Karpathy Coding Principles

Four rules derived from [Andrej Karpathy's observations](https://x.com/karpathy/status/2015883857489522876) on LLM coding pitfalls:

| Principle | What it prevents |
|-----------|-----------------|
| **Think Before Coding** | Silent wrong assumptions, guessing when it should ask |
| **Simplicity First** | Over-engineering, speculative abstractions, feature bloat |
| **Surgical Changes** | Drive-by refactoring, touching code that wasn't asked about |
| **Goal-Driven Execution** | Vague "make it work" loops, no verifiable success criteria |

---

## Install

### Claude (Cowork / Claude Desktop)

1. Download [`lean-dev.skill`](lean-dev.skill)
2. Open Claude → **Settings → Capabilities → Install skill**
3. Drop in the file

### Claude Code (CLI)

Copy the skill file into your global Claude skills directory:

```bash
mkdir -p ~/.claude/skills/lean-dev
curl -o ~/.claude/skills/lean-dev/SKILL.md \
  https://raw.githubusercontent.com/YOUR_USERNAME/lean-dev/main/skills/lean-dev/SKILL.md
```

---

## Usage

**Trigger:** say `lean mode`, `be concise`, `/lean`, or just start a coding session — the skill auto-triggers when you're doing code work.

**Switch levels:**
```
/lean lite    # professional tight
/lean full    # caveman (default)
/lean ultra   # telegraphic
```

**Turn off:**
```
normal mode
stop lean
```

---

## Why Both Together?

Caveman alone makes Claude's *words* shorter.
Karpathy alone makes Claude's *code* smaller.
Together, they make Claude behave like a senior engineer who's been on a team too long to waste words or ship bloat.

---

## License

MIT — use it, fork it, improve it.

---

*Built with [Claude](https://claude.ai) · Inspired by [caveman](https://github.com/JuliusBrussee/caveman) and [Andrej Karpathy's observations](https://x.com/karpathy/status/2015883857489522876)*
