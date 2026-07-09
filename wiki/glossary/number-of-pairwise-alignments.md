---
tags:
  - TYPE__/Executable/Exercise
  - PATH__/Bioinformatics/SequenceAnalysis
  - MODULE__/MultipleSequenceAlignment
  - EXAM_PREP
foundational: 2
prereqs: 1
density: 2
value: 3
CreatedAt: 2026-07-09
LastUpdateAt: 2026-07-09
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# number-of-pairwise-alignments

**Tool**: carta e penna · **Source**: [[raw/Teoria_L7_-MULTIPLE_SEQ_ALIGN.pdf|L7, fase 1 di Feng–Doolittle]]

## Task
Nella **fase 1** dell'[[feng-doolittle-algorithm|allineamento progressivo]] si allineano
**tutte le coppie** di sequenze. Quante coppie servono per $n$ sequenze? Calcolalo per
$n = 5$ e $n = 200$.

## Walkthrough
Ogni coppia è una scelta **non ordinata** di 2 sequenze su $n$ (allineare A con B è come
allineare B con A). È il coefficiente binomiale "$n$ scegli 2":

$$ \binom{n}{2} = \frac{n(n-1)}{2} $$

Intuizione: ognuna delle $n$ sequenze si accoppia con le altre $n-1$ → $n(n-1)$ coppie
**ordinate**; ma ogni coppia è contata **due volte** (A–B e B–A) → si divide per 2.

- $n = 5$: $\dfrac{5 \cdot 4}{2} = \dfrac{20}{2} = \mathbf{10}$
- $n = 200$: $\dfrac{200 \cdot 199}{2} = \dfrac{39\,800}{2} = \mathbf{19\,900}$

## Expected answer
- **5 sequenze → 10** allineamenti a coppie.
- **200 sequenze → 19 900** allineamenti a coppie.

Il numero cresce **quadraticamente** ($\sim n^2/2$): è il motivo per cui
[[clustalw|ClustalW]] diventa **lento** con molte sequenze, e si preferiscono metodi più
veloci come [[muscle|MUSCLE]] (che evitano di calcolare tutte le coppie usando distanze
rapide *k-mer*).

## Concepts exercised
- [[feng-doolittle-algorithm]]
- [[clustalw]]
- [[exact-msa-methods]]

> [!Cool] Cool fact
> La crescita $\frac{n(n-1)}{2}$ è la stessa del "problema delle strette di mano": in una
> stanza di 200 persone che si stringono la mano una volta a testa ci sono **19 900** strette
> — esattamente il numero di allineamenti a coppie per 200 sequenze.
> [source](https://en.wikipedia.org/wiki/Handshaking_lemma)

# TLDR

Il numero di allineamenti a coppie per $n$ sequenze è $\binom{n}{2}=\frac{n(n-1)}{2}$: 10 per
5 sequenze, 19 900 per 200. Crescita quadratica → ClustalW lento con molte sequenze.

# Recitation Anchors

- Formula: $\binom{n}{2} = \frac{n(n-1)}{2}$
- $n=5 \Rightarrow 10$ · $n=200 \Rightarrow 19\,900$
- Crescita **quadratica** $\sim n^2/2$ → ClustalW lento; MUSCLE evita tutte le coppie

# Read aloud

KP.0.Procedure: Il problema.
Nella prima fase dell'allineamento progressivo dobbiamo allineare tutte le coppie possibili
di sequenze. La domanda è: con $n$ sequenze, quante coppie sono?

KP.1.Concept: La formula.
Una coppia è una scelta di due sequenze su $n$, senza contare l'ordine, perché allineare A con
B è la stessa cosa che allineare B con A. Il conto è: ogni sequenza si accoppia con le altre
$n$ meno uno, il che dà $n$ per $n$ meno uno; ma così ho contato ogni coppia due volte, quindi
divido per due. Il risultato è $n$ per $n$ meno uno, diviso due.

KP.2.Numbers: I due casi.
Per cinque sequenze: cinque per quattro fa venti, diviso due fa dieci. Per duecento sequenze:
duecento per centonovantanove fa trentanovemilaottocento, diviso due fa diciannovemila e
novecento. Da dieci a quasi ventimila: la crescita è quadratica, ed è per questo che ClustalW
diventa lento con molte sequenze, mentre MUSCLE resta veloce evitando di calcolare tutte le
coppie.

KP.3.CoolFact: Il problema delle strette di mano.
E qui la curiosità: è lo stesso conto del problema delle strette di mano. In una stanza con
duecento persone, se ognuno stringe la mano a tutti gli altri una volta, ci sono
diciannovemila e novecento strette di mano. Esattamente il numero di allineamenti a coppie per
duecento sequenze.

# Question and Answer

Q. Qual è la formula per il numero di allineamenti a coppie di $n$ sequenze?
A. $\binom{n}{2} = \dfrac{n(n-1)}{2}$.

Q. Quante coppie per 5 sequenze?
A. **10** ($\frac{5\cdot4}{2}$).

Q. Quante coppie per 200 sequenze?
A. **19 900** ($\frac{200\cdot199}{2}$).

Q. Perché si divide per 2?
A. Perché la coppia è **non ordinata**: A–B e B–A sono lo stesso allineamento, contato due
volte in $n(n-1)$.

Q. Come cresce il numero di coppie e quale conseguenza pratica ha?
A. **Quadraticamente** ($\sim n^2/2$): rende [[clustalw|ClustalW]] lento con molte sequenze;
MUSCLE lo evita con distanze rapide.

Q. In quale fase di Feng–Doolittle serve questo calcolo?
A. Nella **fase 1** (allineamenti a coppie → matrice delle distanze).
