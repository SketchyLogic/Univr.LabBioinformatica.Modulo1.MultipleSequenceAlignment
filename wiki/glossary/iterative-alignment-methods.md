---
tags:
  - TYPE__/Concept/Definition
  - PATH__/Bioinformatics/SequenceAnalysis
  - MODULE__/MultipleSequenceAlignment
  - EXAM_PREP
foundational: 3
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

# iterative-alignment-methods

I **metodi iterativi** sono euristiche per il [[multiple-sequence-alignment|MSA]] che
correggono il difetto **greedy** del [[progressive-alignment|progressivo]]: invece di
fissare l'allineamento in un unico passaggio, **calcolano una soluzione sub-ottimale e la
modificano ripetutamente** — con la programmazione dinamica o altri metodi — **finché
converge**, cioè finché il punteggio **non migliora più**.

**Idea.** Un primo allineamento rapido; poi si **ri-allineano** sottogruppi di sequenze (o
si ricostruisce l'albero guida e si riparte), mantenendo la modifica solo se lo score
aumenta. Ripetendo, gli errori iniziali — che il progressivo avrebbe congelato
([[once-a-gap-always-a-gap|"un gap è per sempre"]]) — vengono **riaperti e corretti**.

**Esempi:** **[[muscle|MUSCLE]]**, **[[mafft|MAFFT]]**, IterAlign, Praline. A lezione non
se ne vede il dettaglio.

> [!Hint] Progressivo vs iterativo in una riga.
> Progressivo = *un passaggio, irreversibile*. Iterativo = *molti passaggi, ognuno
> reversibile finché migliora*. Per questo gli iterativi sono più accurati.

# TLDR

I metodi iterativi partono da un allineamento sub-ottimale e lo raffinano ripetutamente
(DP o altro) finché il punteggio converge, riaprendo e correggendo gli errori che il
progressivo congelerebbe. Esempi: MUSCLE, MAFFT.

# Recitation Anchors

- Soluzione sub-ottimale **raffinata ripetutamente** finché **converge** (non migliora più)
- Correggono il difetto **greedy** del progressivo (riaprono i gap)
- Modifica accettata solo se lo **score aumenta**
- Esempi: **MUSCLE**, **MAFFT**, IterAlign, Praline

> [!Cool] Cool fact
> **MAFFT** con raffinamento iterativo (modalità come *L-INS-i*) è tra gli allineatori più
> accurati in assoluto sui benchmark, ma l'iterazione costa: per questo MAFFT offre modalità
> **progressive** rapidissime (*FFT-NS-2*) per decine di migliaia di sequenze — un cursore
> esplicito tra **velocità e accuratezza**.
> [source](https://academic.oup.com/mbe/article/30/4/772/1073398)

# Read aloud

KP.0.Definition: Cosa sono i metodi iterativi.
I metodi iterativi sono un modo per rimediare al difetto principale dell'allineamento
progressivo, cioè la sua avidità. L'idea è semplice: invece di costruire l'allineamento in
un colpo solo e tenerlo così com'è, ne calcoli una prima versione approssimata e poi la
ritocchi più e più volte, finché non riesci più a migliorarla. Quel punto di arrivo si
chiama convergenza.

KP.1.Concept: Riaprire per correggere.
Il cuore del metodo è questo: dopo un primo allineamento veloce, prendi dei sottogruppi di
sequenze e li ri-allinei, oppure ricostruisci l'albero guida e riparti. Ogni modifica la
tieni solo se il punteggio migliora. Così gli errori iniziali, che il progressivo avrebbe
congelato con la regola "un gap è per sempre", qui vengono riaperti e corretti.

KP.2.Connection: Perché sono più accurati.
La differenza con il progressivo si riassume in una frase: il progressivo fa un solo
passaggio, irreversibile; l'iterativo fa molti passaggi, ognuno reversibile finché conviene.
Ecco perché programmi iterativi come MUSCLE e MAFFT tendono a essere più accurati.

KP.3.CoolFact: Il cursore velocità-accuratezza.
E qui il fatto pratico: MAFFT con il raffinamento iterativo è tra gli allineatori più
accurati in assoluto, ma iterare costa tempo. Per questo lo stesso programma offre anche
modalità progressive velocissime per decine di migliaia di sequenze. In pratica hai un
cursore che sposti tra velocità e precisione a seconda di cosa ti serve.

# Question and Answer

Q. In cosa consiste un metodo iterativo per l'MSA?
A. Nel calcolare una soluzione **sub-ottimale** e **modificarla ripetutamente** finché
**converge** (il punteggio non migliora più).

Q. Quale difetto del progressivo correggono e come?
A. Il carattere **greedy**: **riaprono** e ri-allineano parti già fatte, correggendo errori
che "un gap è per sempre" avrebbe congelato.

Q. Quando si accetta una modifica durante l'iterazione?
A. Solo se fa **aumentare lo score** dell'allineamento.

Q. Cosa significa "convergenza" qui?
A. Il momento in cui ulteriori iterazioni **non migliorano** più il punteggio: ci si ferma.

Q. Cita due programmi iterativi.
A. **MUSCLE** e **MAFFT** (anche IterAlign, Praline).

Q. Progressivo vs iterativo in una frase.
A. Progressivo = un passaggio irreversibile; iterativo = molti passaggi, ciascuno
reversibile finché il punteggio migliora.
