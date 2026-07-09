---
tags:
  - TYPE__/Executable/Exercise
  - PATH__/Bioinformatics/SequenceAnalysis
  - MODULE__/MultipleSequenceAlignment
foundational: 2
prereqs: 3
density: 3
value: 3
CreatedAt: 2026-07-09
LastUpdateAt: 2026-07-09
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# guide-tree-clustering-exercise

**Tool**: carta e penna · **Source**: [[raw/Teoria_L7_-MULTIPLE_SEQ_ALIGN.pdf|L7, fase 2 di Feng–Doolittle]]

## Task
Date le identità a coppie di 4 sequenze, (1) costruisci la **matrice delle distanze** e (2)
ricava l'ordine di unione dell'**[[guide-tree|albero guida]]** — cioè la sequenza dei passi
dell'[[progressive-alignment|allineamento progressivo]].

**Identità di sequenza (% SI):**

| | S2 | S3 | S4 |
|---|----|----|----|
| **S1** | 82 | 30 | 28 |
| **S2** | – | 32 | 29 |
| **S3** | – | – | 75 |

## Walkthrough
**Passo 1 — da similarità a distanza.** Uso $d = 100 - \text{SI}\%$ (la % di residui
diversi):

| | S2 | S3 | S4 |
|---|----|----|----|
| **S1** | 18 | 70 | 72 |
| **S2** | – | 68 | 71 |
| **S3** | – | – | 25 |

**Passo 2 — clustering (uniamo prima le più vicine).** La distanza minima è **S1–S2 = 18**
→ formano il primo gruppo `(S1,S2)`. La successiva più piccola è **S3–S4 = 25** → gruppo
`(S3,S4)`. Restano solo i due gruppi, che si uniscono per ultimi (distanze reciproche ~68–72,
grandi). Ordine di unione:

```
        ((S1,S2),(S3,S4))
         /               \
     (S1,S2)           (S3,S4)
      /   \             /   \
    S1     S2         S3     S4
```

## Expected answer
- **Matrice distanze**: come sopra ($100 - \text{SI}\%$).
- **Ordine progressivo**: allinea **prima S1+S2** (le più simili), **poi S3+S4**, **infine**
  i due profili tra loro — esattamente ciò che dice l'albero guida.

> [!Caution] È clustering *approssimato*.
> Qui uso un accorpamento intuitivo del vicino più prossimo; ClustalW usa il
> **neighbor-joining** vero e proprio (modulo 2), che aggiorna le distanze a ogni fusione.
> L'idea — *unire prima le più vicine* — è la stessa.

## Concepts exercised
- [[guide-tree]]
- [[feng-doolittle-algorithm]]
- [[progressive-alignment]]

> [!Cool] Cool fact
> Convertire similarità in distanza con $100 - \text{SI}\%$ è una semplificazione: le
> distanze evolutive "vere" non sono lineari, perché le mutazioni **multiple** sulla stessa
> posizione si nascondono. Modelli come quello di **Jukes–Cantor** (modulo 2) applicano una
> **correzione logaritmica** proprio per questo.
> [source](https://en.wikipedia.org/wiki/Models_of_DNA_evolution)

# TLDR

Da % identità → distanze ($100-\text{SI}\%$) → si uniscono prima le coppie a distanza minima
(S1–S2, poi S3–S4), infine i due gruppi: questo ordine è l'albero guida che pilota
l'allineamento progressivo.

# Recitation Anchors

- $d = 100 - \text{SI}\%$ per ogni coppia → matrice distanze
- Unisci per prima la **distanza minima**; ripeti
- Ordine: (S1,S2) → (S3,S4) → unione dei profili
- ClustalW usa **neighbor-joining** (modulo 2); stessa idea "vicine prima"

# Read aloud

KP.0.Procedure: Cosa dobbiamo fare.
Abbiamo le percentuali di identità tra quattro sequenze e vogliamo due cose: costruire la
matrice delle distanze e capire in che ordine l'albero guida farà unire le sequenze durante
l'allineamento progressivo.

KP.1.Procedure: Da identità a distanza.
Il primo passo è trasformare ogni identità in una distanza, con la regola cento meno la
percentuale di identità. Così, ad esempio, sequenza uno e sequenza due, che hanno
l'ottantadue per cento di identità, distano diciotto. Sequenza tre e sequenza quattro, che
hanno il settantacinque per cento di identità, distano venticinque. Tutte le altre coppie
sono molto più distanti, intorno a settanta.

KP.2.Procedure: Uniamo prima le più vicine.
Adesso costruiamo l'albero unendo sempre le due cose più vicine. La distanza minima è tra
sequenza uno e sequenza due, diciotto: le uniamo per prime. Poi la più piccola rimasta è tra
sequenza tre e quattro, venticinque: secondo gruppo. Restano i due gruppi, lontani tra loro,
che si uniscono per ultimi. L'ordine di allineamento è quindi: prima uno con due, poi tre con
quattro, infine i due gruppi tra loro.

KP.3.Connection: Attenzione, è approssimato.
Qui ho fatto un accorpamento intuitivo del vicino più prossimo. ClustalW usa il vero
neighbor-joining, che ricalcola le distanze a ogni fusione, e lo vedrete nel modulo di
filogenesi. Ma l'idea di fondo è identica: si uniscono prima le sequenze più vicine.

KP.4.CoolFact: Le distanze vere non sono lineari.
E qui il fatto che vale la pena sapere: trasformare l'identità in distanza con cento meno la
percentuale è una semplificazione. Le distanze evolutive vere non crescono in modo lineare,
perché più mutazioni sulla stessa posizione si nascondono a vicenda. Modelli come quello di
Jukes e Cantor applicano proprio una correzione logaritmica per tenerne conto.

# Question and Answer

Q. Come si converte un'identità dell'82% in distanza?
A. $d = 100 - 82 = \mathbf{18}$.

Q. Quali due coppie si uniscono per prime nell'esempio, e perché?
A. **S1–S2** (d=18) e poi **S3–S4** (d=25): sono le distanze **minime**.

Q. Qual è l'ordine di allineamento progressivo risultante?
A. Prima (S1,S2), poi (S3,S4), infine l'unione dei due **profili**.

Q. Che metodo di clustering usa davvero ClustalW per l'albero guida?
A. Il **neighbor-joining** (dettagliato nel modulo 2).

Q. Perché $100-\text{SI}\%$ è solo un'approssimazione della distanza evolutiva?
A. Perché le **mutazioni multiple** sulla stessa posizione si nascondono; servono correzioni
(es. Jukes–Cantor) per la distanza "vera".

Q. Cosa rappresenta concretamente l'albero guida in questo esercizio?
A. L'**ordine dei passi** dell'allineamento progressivo (chi si unisce a chi, e quando).
