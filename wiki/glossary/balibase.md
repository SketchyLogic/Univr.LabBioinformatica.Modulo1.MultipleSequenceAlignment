---
tags:
  - TYPE__/Concept/Definition
  - PATH__/Bioinformatics/SequenceAnalysis
  - MODULE__/MultipleSequenceAlignment
foundational: 2
prereqs: 1
density: 1
value: 3
CreatedAt: 2026-07-09
LastUpdateAt: 2026-07-09
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# balibase

**BAliBASE** (*Benchmark Alignments dataBASE*) è il **database di allineamenti di
riferimento** più usato per **valutare** i programmi di [[multiple-sequence-alignment|MSA]]
([[msa-benchmarking|benchmarking]]).

Contiene allineamenti multipli **affidabili**, costruiti e verificati **manualmente** su base
**strutturale** (struttura 3D nota). Sono organizzati in **categorie** che coprono situazioni
diverse: sequenze molto simili, molto divergenti, con outlier, con grandi inserzioni/
delezioni, con estensioni N/C-terminali. Confrontando l'MSA prodotto da un programma con il
riferimento BAliBASE (via [[msa-benchmarking|SP e TC score]]) si misura oggettivamente
quanto è accurato.

**Riferimenti alternativi:** **PREFAB**, **SABmark**, **HOMSTRAD** — altri database di
allineamenti di riferimento con filosofie simili.

> [!Hint] A cosa serve, in una riga.
> BAliBASE è il "**metro campione**": l'allineamento *giusto* con cui confrontare quello che
> il tuo programma produce. Sui suoi test, [[probcons|ProbCons]] risulta il più accurato.

# TLDR

BAliBASE è il principale database di allineamenti di riferimento per il benchmarking degli
MSA: allineamenti curati a mano su base strutturale, in categorie che coprono casi difficili.
Alternative: PREFAB, SABmark, HOMSTRAD.

# Recitation Anchors

- *Benchmark Alignments dataBASE* — riferimento per **valutare** gli MSA
- Allineamenti **curati a mano** su base **strutturale** (3D)
- **Categorie** per casi diversi (simili, divergenti, outlier, indel grandi)
- Usato con **SP/TC score**; su di esso **ProbCons** è il più accurato
- Alternative: **PREFAB**, **SABmark**, **HOMSTRAD**

> [!Cool] Cool fact
> BAliBASE fu il **primo** grande benchmark su base strutturale per gli MSA (Thompson et al.,
> 1999) e ha di fatto **definito le regole del gioco**: da allora quasi ogni nuovo allineatore
> si "presenta" mostrando il proprio punteggio su BAliBASE.
> [source](https://en.wikipedia.org/wiki/BAliBASE)

# Read aloud

KP.0.Definition: Cos'è BAliBASE.
BAliBASE è il database di allineamenti di riferimento più usato per giudicare i programmi di
allineamento multiplo. Il nome sta per benchmark alignments database, cioè database di
allineamenti campione.

KP.1.Concept: Allineamenti fatti a mano.
La cosa importante è come sono costruiti questi allineamenti di riferimento: a mano, verificati
uno a uno sulla base delle strutture tridimensionali. E sono organizzati in categorie che
coprono i casi difficili: sequenze molto simili tra loro, sequenze molto divergenti, presenza
di outlier, grandi inserzioni e delezioni. Così puoi mettere alla prova un programma in ogni
scenario.

KP.2.Connection: Come si usa.
Nella pratica prendi l'allineamento che il tuo programma ha prodotto, lo confronti con quello
di riferimento di BAliBASE, e misuri quanto coincidono con i punteggi SP e TC. È così che si
stabilisce quanto è accurato un allineatore. E ci sono anche alternative con la stessa
filosofia, come PREFAB, SABmark e HOMSTRAD.

KP.3.CoolFact: Ha definito le regole del gioco.
E qui il fatto storico: BAliBASE è stato il primo grande benchmark su base strutturale per gli
allineamenti multipli, e ha di fatto stabilito le regole del gioco. Da allora, quasi ogni
nuovo programma di allineamento si presenta al mondo mostrando il suo punteggio proprio su
BAliBASE.

# Question and Answer

Q. Cosa significa BAliBASE e a cosa serve?
A. *Benchmark Alignments dataBASE*: è il database di allineamenti di **riferimento** per
**valutare** i programmi di MSA.

Q. Come sono costruiti gli allineamenti di BAliBASE?
A. **Manualmente**, verificati su base **strutturale** (struttura 3D nota).

Q. Perché è organizzato in categorie?
A. Per coprire **situazioni diverse** (sequenze simili, divergenti, outlier, grandi indel) e
stressare i programmi in ogni scenario.

Q. Con quali metriche si confronta un MSA con BAliBASE?
A. Con **SP score** (coppie) e **TC score** (colonne).

Q. Cita due database di riferimento alternativi.
A. **PREFAB**, **SABmark** (anche **HOMSTRAD**).

Q. Quale programma risulta il più accurato sui test BAliBASE, secondo il corso?
A. **ProbCons**.
