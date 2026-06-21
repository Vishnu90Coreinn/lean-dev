# lean-dev ⚡

## Engineering discipline for AI coding assistants

lean-dev is an open-source Claude skill that teaches coding assistants to behave more like experienced engineers.

Instead of immediately generating code, lean-dev encourages AI to:

✓ Ask before assuming
✓ Prefer simple solutions
✓ Make surgical changes
✓ Define success before coding
✓ Communicate with dramatically fewer tokens

**Same intelligence. Better engineering behavior.**

---

## Why lean-dev?

Modern AI coding assistants are incredibly capable.

They're also prone to a few predictable behaviors:

* Making assumptions instead of asking questions
* Over-engineering simple solutions
* Rewriting entire files for small changes
* Producing long explanations when a few lines would do
* Implementing before defining success criteria

Andrej Karpathy summarized it well:

> "The models make wrong assumptions on your behalf and just run along with them without checking. They really like to overcomplicate code and APIs, bloat abstractions, implement a bloated construction over 1000 lines when 100 would do."

lean-dev exists to counter those tendencies.

---

# Quick Example

### Prompt

```text
Refactor my auth module to be more scalable.
```

### Typical AI Response

* Generates new abstractions
* Suggests strategy patterns
* Creates interfaces
* Reorganizes folder structure
* Produces hundreds of lines of code

### lean-dev Response

```text
Need more information first.

1. What's painful about the current auth module?
2. What's the current stack?
3. What future requirements are expected?
4. What constraints cannot change?
5. Do tests already exist?

Wrong assumptions = wasted work.
```

Same intelligence.

Different discipline.

---

# What lean-dev changes

| Principle             | Benefit                     |
| --------------------- | --------------------------- |
| Lean Communication    | Fewer words, same meaning   |
| Think Before Coding   | Reduces wrong assumptions   |
| Simplicity First      | Prevents over-engineering   |
| Surgical Changes      | Produces smaller diffs      |
| Goal-Driven Execution | Creates measurable outcomes |

---

# Before / After

## Lean Communication

### ❌ Typical AI

> "Sure! I'd be happy to help you with that. The issue you're experiencing is most likely caused by the fact that your options object is being recreated on every render cycle. When you pass an inline object as a prop, React's shallow comparison sees it as a different object every time, which can trigger unnecessary re-renders. I would recommend using useMemo to memoize the object and keep its reference stable across renders."

### ✅ lean-dev

> "New object ref each render. Inline options = new ref = child re-renders. Wrap in useMemo."

Same fix.

~80% fewer words.

---

## Think Before Coding

### Prompt

```text
Refactor my auth module to be more scalable.
```

### ❌ Typical AI

Immediately proposes:

* Strategy pattern
* Interfaces
* Event emitters
* Layered architecture
* File reorganization

Without understanding the problem.

### ✅ lean-dev

```text
Need more information first.

1. Current stack?
2. What's broken today?
3. What future requirements exist?
4. Current architecture?
5. Test coverage?
```

Questions before assumptions.

---

## Surgical Changes

### Prompt

```text
Add error handling to this fetch wrapper.
```

### ❌ Typical AI

* Network error handling
* JSON parse handling
* Usage examples
* Multiple try/catch blocks
* Long explanation

~40 lines added.

### ✅ lean-dev

```javascript
async function fetchUser(id) {
  const res = await fetch('/api/users/' + id);

  if (!res.ok)
    throw new Error(`HTTP ${res.status}`);

  return res.json();
}
```

Smallest meaningful change.

---

# How lean-dev works

lean-dev combines two complementary layers.

## Layer 1 — Lean Communication

Reduce verbosity without losing meaning.

Code remains untouched.

Technical accuracy remains intact.

### Modes

| Mode          | Description                          |
| ------------- | ------------------------------------ |
| `/lean lite`  | Professional and concise             |
| `/lean full`  | Aggressively concise (default)       |
| `/lean ultra` | Telegraphic style with abbreviations |

---

## Layer 2 — Engineering Principles

### Think Before Coding

Ask clarifying questions when requirements are unclear.

Avoid guessing.

---

### Simplicity First

Prefer the simplest solution that satisfies the requirement.

Avoid speculative abstractions.

---

### Surgical Changes

Touch only what is necessary.

Avoid drive-by refactors.

---

### Goal-Driven Execution

Define success criteria before implementation.

Verify outcomes before completion.

---

# Best For

* Claude Code users
* Claude Desktop users
* Cursor users
* ChatGPT coding workflows
* GitHub Copilot users
* Developers tired of AI over-engineering
* Teams reviewing AI-generated code

---

# Installation

## Claude Desktop

1. Download `lean-dev.skill`
2. Open Claude
3. Settings → Capabilities → Install Skill
4. Select the file

---

## Claude Code

```bash
mkdir -p ~/.claude/skills/lean-dev

curl -o ~/.claude/skills/lean-dev/SKILL.md \
https://raw.githubusercontent.com/Vishnu90Coreinn/lean-dev/main/skills/lean-dev/SKILL.md
```

---

# Usage

## Enable

```text
lean mode
```

or

```text
be concise
```

or

```text
/lean
```

---

## Modes

```text
/lean lite
/lean full
/lean ultra
```

---

## Disable

```text
normal mode
```

or

```text
stop lean
```

---

# Why combine communication and coding discipline?

Most prompt systems focus on either:

* Better communication
* Better code generation

lean-dev combines both.

It teaches AI to:

* Think before coding
* Write less
* Change less
* Assume less
* Verify more

The result is an assistant that behaves more like an experienced engineer and less like an eager intern.

---

# License

MIT

Use it, modify it, fork it, improve it.

---

Built by Vishnu Raj

Inspired by Julius Brussee's Caveman and Andrej Karpathy's observations on LLM coding behavior.
