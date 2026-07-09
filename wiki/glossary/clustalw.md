---
tags:
  - TYPE__/Concept/Model
  - PATH__/Bioinformatics/SequenceAnalysis
  - MODULE__/MultipleSequenceAlignment
  - EXAM_PREP
foundational: 5
prereqs: 2
density: 2
value: 5
CreatedAt: 2026-07-09
LastUpdateAt: 2026-07-09
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# clustalw

**ClustalW** (1994) è il **capostipite** dei programmi di
[[progressive-alignment|allineamento progressivo]] e a lungo il più usato per il
[[multiple-sequence-alignment|MSA]]. Implementa lo schema
[[feng-doolittle-algorithm|Feng–Doolittle]] in 3 fasi (coppie → albero guida → progressione)
e produce un **allineamento globale**. Il suo successore moderno è **Clustal Omega**.

**Cosa aggiunge la "W".** La `W` non è un'iniziale: indica i **miglioramenti** rispetto al
progressivo puro, pensati per non farsi ingannare da sequenze mal bilanciate:
- **Pesi (weights) sulle sequenze** — le sequenze molto simili tra loro (gruppi
  sovra-rappresentati) ricevono peso minore, così non **dominano** l'allineamento.
- **Penalità di gap posizione-specifiche** — i gap sono scoraggiati o favoriti a seconda
  del contesto locale (es. più permessi in regioni già ricche di gap o in loop).
- **Scelta dinamica della matrice** di sostituzione ([[pam-blosum|PAM/BLOSUM]]) in base
  alla **divergenza** delle sequenze da allineare.

**Output.** Sotto l'allineamento, ClustalW annota la qualità di ogni colonna con simboli:
`*` = identità (colonna conservata), `:` = sostituzione conservativa forte, `.` = debole,
spazio = nessuna conservazione.

> [!Caution] Limiti da citare.
> ClustalW eredita il difetto **greedy** del progressivo (errori iniziali propagati), è
> **lento** su molte sequenze ([[number-of-pairwise-alignments|$n(n-1)/2$ coppie]]), e dal
> 1994 non è più aggiornato. È il **riferimento** con cui si confrontano i programmi nuovi,
> che spesso fanno meglio ([[muscle|MUSCLE]], [[probcons|ProbCons]]).

# TLDR

ClustalW (1994) è il progressivo capostipite: 3 fasi Feng–Doolittle, allineamento globale.
La "W" = pesi sulle sequenze + gap penalty posizione-specifiche + matrice scelta per
divergenza. È lento e greedy, resta il riferimento ma è superato da MUSCLE/ProbCons.

# Recitation Anchors

- **Capostipite** progressivo, 1994; oggi **Clustal Omega**
- Schema [[feng-doolittle-algorithm|Feng–Doolittle]], allineamento **globale**
- "W" = **Weights** + **gap penalty posizione-specifiche** + **matrice dinamica** (divergenza)
- Simboli output: `*` identità · `:` conservazione forte · `.` debole
- **Greedy**, **lento** ($n(n-1)/2$), non più aggiornato → **riferimento** superato

> [!Cool] Cool fact
> L'articolo di ClustalW (Thompson, Higgins & Gibson, 1994) è tra i **più citati della
> storia della scienza**: Nature lo ha inserito nella sua classifica dei top-100 paper di
> tutti i tempi, con oltre **60.000** citazioni — praticamente ogni studio che allinea
> sequenze lo cita. [source](https://www.nature.com/articles/nature.2014.16224)

# Read aloud

KP.0.Definition: Cos'è ClustalW.
ClustalW è il nonno dei programmi di allineamento multiplo: è uscito nel 1994, è stato per
anni il più usato, e ancora oggi è il metro di paragone per i programmi nuovi. Segue lo
schema progressivo di Feng e Doolittle, in tre fasi, e produce un allineamento globale, cioè
che copre le sequenze per intero.

KP.1.Concept: Cosa significa la W.
La W nel nome non è un'iniziale a caso: sta per i miglioramenti che ClustalW aggiunge al
progressivo semplice. Primo, i pesi sulle sequenze: se hai un gruppo di sequenze quasi
identiche, queste rischierebbero di dominare l'allineamento, così ClustalW le pesa di meno.
Secondo, le penalità di gaps che cambiano da posizione a posizione. Terzo, la scelta della
matrice di sostituzione in base a quanto sono divergenti le sequenze da confrontare.

KP.2.Procedure: Come leggere l'output.
Sotto le sequenze allineate, ClustalW scrive una riga di simboli che ti dice quanto è buona
ogni colonna: un asterisco significa identità, quindi colonna perfettamente conservata; i
due punti indicano una sostituzione conservativa forte, il punto una debole, e lo spazio
vuoto nessuna conservazione.

KP.3.Concept: I limiti.
ClustalW porta con sé il difetto del progressivo: è avido, gli errori iniziali si
propagano. Inoltre è lento quando le sequenze sono tante, perché deve fare tutte le coppie,
e dal 1994 non viene più aggiornato. Resta il riferimento, ma programmi come MUSCLE o
ProbCons spesso fanno meglio.

KP.4.CoolFact: Uno dei paper più citati di sempre.
E il fatto sorprendente: l'articolo di ClustalW è tra i più citati nella storia della
scienza. La rivista Nature lo ha messo nella classifica dei cento paper più citati di tutti
i tempi, con oltre sessantamila citazioni. Praticamente chiunque allinei sequenze lo cita.

# Question and Answer

Q. Cosa indica la "W" in ClustalW?
A. Non è un'iniziale: segnala i **miglioramenti** — **W**eights sulle sequenze, gap penalty
**posizione-specifiche**, scelta **dinamica** della matrice per divergenza.

Q. ClustalW produce un allineamento locale o globale?
A. **Globale**.

Q. A cosa servono i pesi sulle sequenze?
A. A evitare che gruppi di sequenze molto simili (sovra-rappresentati) **dominino**
l'allineamento.

Q. Cosa significano i simboli `*`, `:`, `.` nell'output?
A. `*` identità (colonna conservata), `:` sostituzione conservativa **forte**, `.` **debole**,
spazio = nessuna conservazione.

Q. Perché ClustalW è "il riferimento" ma spesso superato?
A. Perché è il primo/standard storico con cui si confrontano i nuovi programmi, ma essendo
**greedy** e non più aggiornato, MUSCLE e ProbCons danno spesso allineamenti migliori.

Q. Qual è lo schema algoritmico che ClustalW implementa?
A. [[feng-doolittle-algorithm|Feng–Doolittle]]: coppie → matrice distanze → albero guida →
allineamento progressivo.

Q. Perché ClustalW è lento con molte sequenze?
A. Perché la fase 1 richiede tutti gli $\frac{n(n-1)}{2}$ allineamenti a coppie (vedi
[[number-of-pairwise-alignments]]).
