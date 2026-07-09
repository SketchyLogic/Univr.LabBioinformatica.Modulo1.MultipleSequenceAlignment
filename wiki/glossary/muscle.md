---
tags:
  - TYPE__/Concept/Model
  - PATH__/Bioinformatics/SequenceAnalysis
  - MODULE__/MultipleSequenceAlignment
  - EXAM_PREP
foundational: 4
prereqs: 2
density: 2
value: 4
CreatedAt: 2026-07-09
LastUpdateAt: 2026-07-09
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# muscle

**MUSCLE** (*MUltiple Sequence Comparison by Log-Expectation*) è un allineatore multiplo
**progressivo + [[iterative-alignment-methods|iterativo]]**: nuovo, **molto veloce** e
accurato, è oggi un'alternativa diretta a [[clustalw|ClustalW]] che spesso lo supera.

**Come lavora (a grandi linee):**
1. **Bozza progressiva** rapida — un primo MSA costruito velocemente con un albero guida
   grezzo (basato su misure di similarità veloci, tipo *k-mer*, senza allineare tutte le
   coppie: per questo è più rapido di ClustalW).
2. **Ricalcolo dell'albero** dalla bozza e secondo allineamento progressivo migliorato.
3. **Raffinamento iterativo**: si spezza ripetutamente l'albero, si ri-allineano i due
   sotto-gruppi e si tiene la modifica solo se lo score aumenta — finché **converge**.

È l'esempio tipico con cui a lezione si illustra il **metodo iterativo**. Nella lezione L7
è definito "**nuovo programma, molto buono e molto veloce**, che sta avendo più successo di
ClustalW".

> [!Caution] Nei lab.
> MUSCLE è accessibile via web (es. all'**EBI**, `ebi.ac.uk/Tools/msa/muscle`) e da riga di
> comando: nelle esercitazioni serve a produrre l'MSA da dare poi a protdist/neighbor per
> l'albero.

# TLDR

MUSCLE è un allineatore progressivo + iterativo, veloce e accurato: bozza progressiva rapida
(distanze k-mer) → ricalcolo albero → raffinamento iterativo fino a convergenza. Alternativa
diretta a ClustalW, spesso migliore.

# Recitation Anchors

- Nome = *MUltiple Sequence Comparison by Log-Expectation*
- **Progressivo + iterativo**, **veloce** e accurato
- Bozza rapida (distanze **k-mer**) → ricalcolo albero → **raffinamento iterativo** → converge
- Alternativa diretta a **ClustalW**, spesso migliore
- Accessibile all'**EBI**; usato nei lab per generare l'MSA

> [!Cool] Cool fact
> Nei test di riferimento MUSCLE combina alta accuratezza e **velocità estrema**: nel paper
> originale (Edgar, 2004) allineava migliaia di sequenze in tempi di **ordini di grandezza**
> inferiori a ClustalW, pur restando competitivo o migliore in accuratezza su BAliBASE.
> [source](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-5-113)

# Read aloud

KP.0.Definition: Cos'è MUSCLE.
MUSCLE è un programma di allineamento multiplo il cui nome, per esteso, significa "confronto
multiplo di sequenze mediante log-expectation". La cosa da ricordare è che è nuovo, molto
veloce e accurato, ed è oggi una delle alternative principali a ClustalW, che spesso batte.

KP.1.Procedure: I tre momenti.
MUSCLE lavora combinando progressivo e iterativo. Prima costruisce una bozza rapida:
stima le somiglianze in modo veloce, senza allineare tutte le coppie come fa ClustalW, e da
lì tira su un primo allineamento. Poi ricalcola l'albero guida a partire da questa bozza e
rifà l'allineamento in modo migliore. Infine raffina: spezza ripetutamente l'albero,
ri-allinea i due pezzi, e tiene la modifica solo se il punteggio cresce, fino a convergere.

KP.2.Connection: L'esempio di metodo iterativo.
È proprio con MUSCLE che a lezione si illustra il concetto di metodo iterativo. E la ragione
per cui è più veloce di ClustalW sta nel primo passo: evitando di allineare tutte le coppie
di sequenze, taglia il costo più pesante.

KP.3.CoolFact: Ordini di grandezza più veloce.
E qui il numero che colpisce: nel lavoro originale MUSCLE allineava migliaia di sequenze in
tempi di ordini di grandezza inferiori a ClustalW, restando allo stesso tempo competitivo o
migliore in accuratezza sui benchmark. Veloce e preciso insieme: una combinazione rara.

# Question and Answer

Q. Cosa significa l'acronimo MUSCLE?
A. *MUltiple Sequence Comparison by Log-Expectation*.

Q. A quali due famiglie di metodi appartiene MUSCLE?
A. È **progressivo** e **iterativo** insieme.

Q. Perché MUSCLE è più veloce di ClustalW nella prima fase?
A. Perché stima le distanze con misure rapide (**k-mer**) **senza** allineare tutte le
coppie di sequenze.

Q. In cosa consiste il raffinamento iterativo di MUSCLE?
A. Spezza l'albero, **ri-allinea** i due sotto-gruppi e tiene la modifica solo se lo score
aumenta, finché **converge**.

Q. Come lo definisce la lezione L7?
A. "Nuovo programma, molto buono e molto veloce, che sta avendo più successo di ClustalW".

Q. A cosa serve MUSCLE nelle esercitazioni di laboratorio?
A. A produrre l'**MSA** che poi alimenta la pipeline filogenetica (protdist/neighbor).
