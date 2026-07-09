---
tags:
  - TYPE__/Concept/Argument
  - PATH__/Bioinformatics/SequenceAnalysis
  - MODULE__/MultipleSequenceAlignment
  - EXAM_PREP
foundational: 4
prereqs: 3
density: 3
value: 4
CreatedAt: 2026-07-09
LastUpdateAt: 2026-07-09
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# consistency-based-alignment

I metodi **basati sulla consistenza** sono euristiche potenti e accurate per il
[[multiple-sequence-alignment|MSA]] che superano il difetto **greedy** del
[[progressive-alignment|progressivo]] usando l'informazione di **tutte** le sequenze, non
solo della coppia che si sta allineando.

**Il concetto (A–B–C).** Se ho tre sequenze A, B, C e allineo A con B e B con C, ho
**implicitamente** allineato anche A con C. Ma questo allineamento *implicito* può risultare
**incoerente** (inconsistente) rispetto all'allineamento **diretto** A–C. L'idea è cercare
un MSA che **massimizzi la consistenza**: ogni coppia di residui viene allineata in modo
**coerente con quello che dicono le altre sequenze** (transitività
$x_i \sim z_k,\ z_k \sim y_j \Rightarrow x_i \sim y_j$).

**Come.** Si costruisce una **libreria** di allineamenti a coppie — locali ad alto punteggio
e globali a lungo raggio — e da essa si ricavano **vincoli**: appaiamenti supportati da
molte sequenze pesano di più. L'MSA finale è quello che soddisfa al meglio questi vincoli.

**Esempi:** **[[t-coffee|T-Coffee]]**, **[[probcons|ProbCons]]**, PRRP, DIALIGN. Sono tra i
metodi **più accurati** (ProbCons è spesso il migliore sui benchmark), al prezzo di essere
più **lenti**.

> [!Hint] La frase da ricordare.
> "Se A~B e B~C, allora A~C": un buon MSA non deve solo allineare bene ogni coppia, ma
> essere **coerente** su tutte le coppie contemporaneamente.

# TLDR

I metodi di consistenza cercano l'MSA più coerente su *tutte* le sequenze: se A~B e B~C
allora A~C. Costruiscono una libreria di allineamenti a coppie, ne ricavano vincoli
(appaiamenti supportati da più sequenze pesano di più) e massimizzano la consistenza. Molto
accurati (T-Coffee, ProbCons), più lenti.

# Recitation Anchors

- Usano l'informazione di **tutte** le sequenze, non solo della coppia corrente
- Concetto **A–B–C**: $A\sim B,\ B\sim C \Rightarrow A\sim C$ (transitività)
- Allineamento implicito può essere **incoerente** col diretto → massimizzo la **consistenza**
- **Libreria** di allineamenti a coppie (locali + globali) → **vincoli** pesati
- Esempi: **T-Coffee**, **ProbCons**, PRRP, DIALIGN
- Molto **accurati**, più **lenti**

> [!Cool] Cool fact
> L'idea di consistenza fu formalizzata da **T-Coffee** (Notredame, Higgins & Heringa,
> 2000): usando una libreria che combina allineamenti **locali e globali**, riduce
> drasticamente gli errori del progressivo puro — ed è alla base dell'intera famiglia
> "consistency-based" moderna. [source](https://pubmed.ncbi.nlm.nih.gov/10964570/)

# Read aloud

KP.0.Definition: Cosa vuol dire "basato sulla consistenza".
I metodi basati sulla consistenza sono tra gli allineatori più potenti e precisi che abbiamo.
La loro forza è che, quando decidono come allineare due sequenze, non guardano solo quelle
due: tengono conto di tutte le altre. Così superano il difetto avido del progressivo, che
invece si accontenta di una coppia alla volta.

KP.1.Concept: Il concetto A, B, C.
Il cuore dell'idea si spiega con tre sequenze. Chiamiamole A, B e C. Se allineo A con B, e
poi B con C, ho già detto implicitamente qualcosa anche su come A si allinea con C. Il
problema è che questo allineamento implicito potrebbe non essere d'accordo con
l'allineamento diretto tra A e C. Sarebbero incoerenti. Il metodo cerca allora
l'allineamento multiplo che rende tutte queste informazioni il più possibile coerenti tra
loro: se A somiglia a B e B somiglia a C, allora anche A deve somigliare a C.

KP.2.Procedure: La libreria di vincoli.
In pratica si costruisce una libreria di allineamenti a coppie, sia locali ad alto punteggio
sia globali a lungo raggio. Da questa libreria si ricavano dei vincoli: un appaiamento tra
due residui che è sostenuto da molte sequenze pesa di più. L'allineamento finale è quello
che rispetta al meglio tutti questi vincoli.

KP.3.Connection: Il prezzo dell'accuratezza.
Programmi come T-Coffee e ProbCons usano proprio questa strategia, e sono tra i più accurati
in circolazione: ProbCons è spesso il migliore nei test di riferimento. Il prezzo da pagare
è la lentezza, perché guardare tutte le sequenze insieme costa di più.

KP.4.CoolFact: L'idea nasce con T-Coffee.
E qui la nota storica: l'idea di consistenza è stata formalizzata da T-Coffee nel 2000.
Combinando allineamenti locali e globali in un'unica libreria, T-Coffee riduce moltissimo
gli errori del progressivo puro, e da lì è nata l'intera famiglia dei metodi basati sulla
consistenza.

# Question and Answer

Q. Qual è il concetto di consistenza, spiegato con tre sequenze A, B, C?
A. Se A si allinea con B e B con C, allora **implicitamente** A si allinea con C; si cerca
l'MSA in cui questo allineamento implicito è **coerente** con quello diretto ($A\sim B,
B\sim C \Rightarrow A\sim C$).

Q. In cosa questi metodi differiscono dal progressivo puro?
A. Usano l'informazione di **tutte** le sequenze per guidare ogni appaiamento, non solo
della coppia corrente → meno errori propagati.

Q. Cos'è la "libreria" nei metodi di consistenza?
A. Un insieme di **allineamenti a coppie** (locali ad alto punteggio + globali a lungo
raggio) da cui si ricavano i **vincoli** per l'MSA.

Q. Un appaiamento tra due residui: cosa lo rende più "pesante"?
A. Essere **sostenuto/coerente** con molte altre sequenze della libreria.

Q. Cita due allineatori basati sulla consistenza.
A. **T-Coffee** e **ProbCons** (anche PRRP, DIALIGN).

Q. Qual è il compromesso di questi metodi?
A. Sono molto **accurati** ma più **lenti** del progressivo.
