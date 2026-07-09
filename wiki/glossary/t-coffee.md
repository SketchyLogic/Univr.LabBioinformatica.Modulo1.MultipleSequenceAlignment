---
tags:
  - TYPE__/Concept/Model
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

# t-coffee

**T-Coffee** (2000) — *Tree-based Consistency Objective Function for alignmEnt Evaluation* —
è un allineatore [[consistency-based-alignment|basato sulla consistenza]]. Attraverso un
procedimento **progressivo simile a ClustalW**, determina un MSA che sia il **più possibile
coerente con vincoli esterni**.

**I vincoli** derivano da un insieme di **allineamenti a coppie** (locali *e* globali) tra
le sequenze da allineare; l'MSA finale deve soddisfarli il più possibile. Sono di due tipi:
- **Primari** — a ciascun appaiamento di amminoacidi $i,j$ danno come peso la **sequence
  similarity** ottenuta dal relativo allineamento a coppie;
- **Estesi** — misurano **quante volte** quell'appaiamento $i,j$ si ritrova, in modo
  coerente, anche negli **altri** allineamenti possibili (cioè passando per una terza
  sequenza).

Così un appaiamento supportato da molte sequenze pesa di più: nell'esempio della lezione
l'appaiamento **GP** avrà più peso di **YF** perché più **coerente**.

**In più — informazione strutturale.** T-Coffee può **integrare le strutture 3D** nel
realizzare l'allineamento (modalità **[[expresso-structure-based-alignment|Expresso]]**),
migliorandone la qualità quando sono note le strutture (PDB). Il sito `tcoffee.org` offre
anche vari tool per **valutare** gli MSA.

# TLDR

T-Coffee (2000) è un metodo di consistenza: da una libreria di allineamenti a coppie (locali
+ globali) ricava vincoli primari (similarità) ed estesi (coerenza via terze sequenze), poi
allinea progressivamente massimizzandone il soddisfacimento. Può integrare strutture 3D
(Expresso).

# Recitation Anchors

- Nome = *Tree-based Consistency Objective Function for alignmEnt Evaluation* (2000)
- Progressivo **simile a ClustalW**, ma guidato da **vincoli** di consistenza
- Vincoli da libreria di coppie **locali + globali**
- **Primari** = similarità della coppia · **Estesi** = coerenza via terze sequenze
- Appaiamento più coerente pesa di più (es. **GP > YF**)
- Può integrare **strutture 3D** ([[expresso-structure-based-alignment|Expresso]]); tool di valutazione su `tcoffee.org`

> [!Cool] Cool fact
> T-Coffee è nato come acronimo con un gioco di parole: sta per *Tree-based Consistency
> Objective Function for alignmEnt Evaluation*, ma "coffee" richiama anche il metodo che
> "mescola" (come un caffè) allineamenti locali e globali in un'unica libreria coerente.
> [source](https://en.wikipedia.org/wiki/T-Coffee)

# Read aloud

KP.0.Definition: Cos'è T-Coffee.
T-Coffee è un allineatore multiplo del 2000 che appartiene alla famiglia dei metodi basati
sulla consistenza. Costruisce l'allineamento con un procedimento progressivo, simile a
ClustalW, ma con una differenza fondamentale: cerca un allineamento che sia il più possibile
coerente con dei vincoli esterni.

KP.1.Concept: Da dove vengono i vincoli.
Questi vincoli nascono da un insieme di allineamenti a coppie tra le sequenze, sia locali sia
globali. L'allineamento finale deve rispettarli il più possibile. Ce ne sono di due tipi. I
vincoli primari danno a ogni appaiamento di amminoacidi un peso pari alla somiglianza
ottenuta dal loro allineamento a coppie diretto. I vincoli estesi, invece, contano quante
volte quello stesso appaiamento ricompare, in modo coerente, anche negli altri allineamenti
possibili, cioè passando attraverso una terza sequenza.

KP.2.Concept: Chi è più coerente pesa di più.
Il risultato è che un appaiamento sostenuto da molte sequenze conta di più. Nell'esempio
della lezione, l'appaiamento tra glicina e prolina pesa più di quello tra tirosina e
fenilalanina, semplicemente perché è più coerente con il resto delle sequenze.

KP.3.Connection: L'aggancio alla struttura.
Un'ultima cosa importante: T-Coffee può anche integrare le informazioni sulle strutture
tridimensionali quando sono disponibili, in una modalità chiamata Expresso. E il suo sito
mette a disposizione anche strumenti per valutare la qualità degli allineamenti ottenuti.

KP.4.CoolFact: Il nome è un gioco di parole.
E qui la curiosità sul nome: T-Coffee è l'acronimo di una lunga frase inglese sulla funzione
obiettivo basata su consistenza e albero, ma la parola "coffee", caffè, richiama anche
l'idea di mescolare insieme, come in una tazza, allineamenti locali e globali in un'unica
libreria coerente.

# Question and Answer

Q. Cosa significa l'acronimo T-Coffee?
A. *Tree-based Consistency Objective Function for alignmEnt Evaluation*.

Q. A quale famiglia di metodi appartiene e con quale schema costruisce l'MSA?
A. Ai metodi **basati sulla consistenza**; usa un procedimento **progressivo** (simile a
ClustalW) guidato da vincoli.

Q. Che differenza c'è tra vincoli primari ed estesi?
A. I **primari** pesano un appaiamento con la **similarità** del suo allineamento a coppie
diretto; gli **estesi** contano quanto quell'appaiamento è **coerente** con gli altri
allineamenti (via terze sequenze).

Q. Perché nell'esempio l'appaiamento GP pesa più di YF?
A. Perché è più **coerente**: ricompare/è supportato in più allineamenti rispetto a YF.

Q. Cosa può integrare T-Coffee per migliorare l'allineamento, e in quale modalità?
A. Le **strutture 3D** (dal PDB), nella modalità
[[expresso-structure-based-alignment|Expresso]].

Q. Oltre ad allineare, cosa offre l'ambiente tcoffee.org?
A. Vari **tool per valutare** gli MSA ottenuti.
