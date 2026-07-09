# Skill: Complexity Layers

**Invoke when** the user asks to "complexity-layers", "layer this concept", "explain in three levels", "spiega a livelli / a tre livelli di complessità", "stratifica il concetto", or otherwise wants a concept presented at **three escalating depths** meant to be read in order. Per `CLAUDE.md`, also reach for it proactively in two cases: **(a)** a **hard or oversized concept** whose flat glossary entry would burst the 50–75 line limit *by depth, not breadth*; **(b)** an **arc recap** dense enough that one flat Key Concepts page would overwhelm or under-serve.

**Goal**: express one concept at **three complexity levels** designed to be consumed **sequentially** — Level 1 first, then 2, then 3. Each level assumes the reader has just read the one before it and **adds something new**: more mechanism, more rigour, more critical detail. A learner who stops after any level should have a *complete, self-consistent* understanding for that depth; a learner who reads all three should reach exam-topping mastery.

## The three levels

The levels are the **same concept at increasing depth**, never three different topics. Higher levels *build on* lower ones — they assume the previous level and do not re-teach it from scratch.

- **Livello 1 — L'essenziale** — the non-negotiable core: what every student must take home. Blunt definitions to memorise, the one-line "what it is / what it's for", and **intuition over rigour**. Prefer a plain analogy or a memorable phrasing to a formal treatment. If the reader remembers only this, they still pass the basic question. Shortest level: a few sentences or tight bullets.

- **Livello 2 — Il funzionamento** — the working understanding: **how it works and why**. Unpacks the mechanism behind the Level-1 slogan, the steps/phases, the reason it's true, and the key contrasts and connections (how it differs from the neighbouring concept, when you'd use it). This is the **good exam-answer** level — enough to earn the marks, name the mechanism, and place the concept among its alternatives.

- **Livello 3 — La padronanza** — what you expect from a student who studied the material *particularly well*: **critical questions, formula details, methodology, edge cases, trade-offs, quantitative results**. The failure modes, the assumptions that can break, the derivation or the exact numbers, the "why this and not that" a grader probes with a follow-up. May use full LaTeX and cite specific figures.

## What you produce

**Three separate files**, one per level, forming **one layered set** (same subject, three depths):

```
<filename>.level1.md
<filename>.level2.md
<filename>.level3.md
```

`<filename>` is the look-up name, and the set's home depends on what you're layering:
- **A concept** → `wiki/glossary/` (e.g. `clustalw.level1.md`), `<filename>` = the normal glossary-entry name.
- **An arc recap** → `wiki/pages/` as `{arc}-key-concepts.level1/2/3.md` — this *replaces* the arc's single Key Concepts page; the `.level1` file is its must-know layer.

- **Frontmatter**: each file carries the standard frontmatter (see `CLAUDE.md`) and the **same** `TYPE__` / `PATH__` / `MODULE__` tags, plus the `COMPLEXITY_LAYERS` flag on every file. Only the numeric properties escalate across the set — raise `prereqs` and `density` from `.level1` to `.level3` (e.g. prereqs 1→3→5, density 1→3→5); keep `foundational` and `value` consistent since it's one subject.
- **Language**: content follows the file's subject convention — **Italian for this subject** (English terms kept where standard: *guide tree*, *gap penalty*, *SP score*…). Math in LaTeX (`$...$`, `$$...$$`), and only from Level 2 onward unless the concept is inherently a formula.
- **Not standalone entries.** The level files are **parts of one layered set**, not independent glossary entries, and are therefore exempt from *all* per-entry mandatory sections (`# TLDR`, `# Recitation Anchors`, `[!Cool]`, `# Read aloud`, `# Question and Answer`) — `.level1` already serves as the must-know core. Keep the layers lean.

## Structure of each file

Every level file opens with the concept title as `# <title> — livello N`, then a one-line orientation of what *this* level covers, then the body.

```markdown
---
<standard glossary frontmatter; shared tags; escalating prereqs/density>
---

# <Concept> — livello 1: l'essenziale
> [!Info] Set a livelli · Prossimo: [[<filename>.level2]]

<blunt definition + intuition; what must be memorised>
```

- **Cross-link the chain in order.** `.level1` links forward to `[[<filename>.level2]]`; `.level2` links **back** to `[[<filename>.level1]]` and **forward** to `[[<filename>.level3]]`; `.level3` links back to `[[<filename>.level2]]`. Use the `> [!Info] Set a livelli` callout at the top of each file for this navigation.
- **Open Level 2 and Level 3** with one clause naming *what this level adds* (e.g. "Oltre alla definizione, il *come*: …"), so the escalation is explicit.
- Interlink to other concepts with `[[wiki-links]]` as usual.

When creating or editing these files, follow the standard AI metadata rules (set `CreatedAt`/`LastUpdateAt`/`GeneratedBy` on create, only `LastUpdateAt` on update; never touch human-only fields). Register all three in `index.md` as one grouped set, and append to `log.md`.

## The core rule — every level must earn its place

> [!Danger] A higher level that only restates the one below it is wasted.
> Repetition **across** files is allowed only as the minimal bridge needed to build on. Before finalising, check each level with two tests:
> 1. **Adds value?** Delete the file — is real understanding lost? If not, it's filler: cut it or deepen it.
> 2. **Builds up?** Does it *assume* the previous level rather than re-explain it, and take the reader strictly further?

## Quality bar

- **Same concept, three depths.** Not three subtopics — one idea seen progressively closer, split across three files.
- **Monotone escalation.** L1 ⊂ L2 ⊂ L3 in substance: nothing important in a lower level contradicts or disappears in a higher one; each file adds a new layer.
- **Each file stands alone at its depth.** Reading only `.level1` (or `.level2`) leaves a coherent, correct — if partial — picture.
- **L1 is memorisable, L3 is examinable-hard.** L1 is a slogan you could recite; L3 answers the critical follow-up a top grader asks.
- **Navigable chain.** Every file points to its neighbours; a reader can walk 1→2→3 without hunting.
- **No padding.** If a concept genuinely has only two depths, produce `.level1` and `.level2` and say so — don't invent a third file to fill the pattern.

> [!Example] Typical trigger
> "Spiega ClustalW a tre livelli di complessità." → create three files in `wiki/glossary/`:
> - **`clustalw.level1.md`** — allineatore multiplo *progressivo*, capostipite: allinea prima le sequenze più simili e prosegue lungo un albero guida.
> - **`clustalw.level2.md`** — le 3 fasi di Feng–Doolittle (coppie NW → matrice distanze → albero guida NJ → allineamento progressivo), la regola "un gap è per sempre", cosa aggiunge la "W" (pesi, gap posizione-specifici, matrice dinamica).
> - **`clustalw.level3.md`** — perché è *greedy* e gli errori iniziali si propagano; costo $\frac{n(n-1)}{2}$ allineamenti a coppie; confronto quantitativo con MUSCLE/ProbCons su BAliBASE; quando l'euristica progressiva fallisce (sequenze molto divergenti).
