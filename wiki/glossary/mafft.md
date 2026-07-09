---
tags:
  - TYPE__/Concept/Model
  - PATH__/Bioinformatics/SequenceAnalysis
  - MODULE__/MultipleSequenceAlignment
foundational: 3
prereqs: 2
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

# mafft

**MAFFT** (*Multiple Alignment using Fast Fourier Transform*) è un allineatore multiplo
**veloce** e accurato, esempio di metodo [[iterative-alignment-methods|iterativo]] (con una
componente progressiva).

**L'idea distintiva.** MAFFT individua rapidamente le **regioni omologhe** tra le sequenze
usando la **trasformata di Fourier veloce (FFT)**: rappresenta ogni amminoacido con
proprietà fisico-chimiche (es. volume, polarità) e, tramite la FFT, trova in modo efficiente
i segmenti che si corrispondono — molto più rapido che confrontare residuo per residuo. Su
questa base costruisce l'MSA e lo **raffina iterativamente**.

**Perché citarlo.** È l'**alternativa a ClustalW** basata su FFT, con un ottimo
**compromesso velocità/accuratezza**, adatto anche a **molte** sequenze. Nei lab (es.
pipeline `mobyle.pasteur.fr`) è uno dei programmi con cui si genera l'allineamento prima di
costruire l'albero.

> [!Hint] Come distinguerlo dagli altri.
> **MAFFT = FFT** (trova le regioni omologhe con la trasformata di Fourier). **MUSCLE** =
> log-expectation + iterazione. **T-Coffee/ProbCons** = consistenza. Tre "trucchi" diversi
> per battere ClustalW.

# TLDR

MAFFT usa la trasformata di Fourier (FFT) per individuare rapidamente le regioni omologhe,
poi raffina iterativamente: veloce, accurato, ottimo compromesso, adatto a molte sequenze.
Alternativa a ClustalW.

# Recitation Anchors

- Nome = *Multiple Alignment using Fast Fourier Transform*
- Trova le **regioni omologhe** con la **FFT** (residui → proprietà fisico-chimiche)
- **Veloce** + **raffinamento iterativo**; buon compromesso velocità/accuratezza
- Adatto a **molte** sequenze; alternativa a ClustalW
- Usato nei lab (`mobyle.pasteur.fr`) per generare l'MSA

> [!Cool] Cool fact
> Grazie all'approccio FFT, MAFFT scala a insiemi enormi: le sue modalità rapide allineano
> **decine di migliaia** di sequenze, e MAFFT è oggi uno degli allineatori più usati per
> dataset di grandi dimensioni (es. in filogenomica e studi virali).
> [source](https://academic.oup.com/mbe/article/30/4/772/1073398)

# Read aloud

KP.0.Definition: Cos'è MAFFT.
MAFFT è un programma di allineamento multiplo veloce e accurato. Il suo nome, per esteso,
dice già il trucco: allineamento multiplo usando la trasformata di Fourier veloce.

KP.1.Concept: La trasformata di Fourier per trovare l'omologia.
L'idea distintiva è questa: invece di confrontare le sequenze residuo per residuo, MAFFT
rappresenta ogni amminoacido con le sue proprietà fisico-chimiche, come volume e polarità, e
poi usa la trasformata di Fourier per individuare in fretta le regioni che si corrispondono
tra le sequenze. È lo stesso strumento matematico che si usa per l'analisi dei segnali, qui
messo al servizio dell'allineamento. Trovate le regioni omologhe, costruisce l'allineamento e
lo raffina iterativamente.

KP.2.Connection: Uno dei tanti modi di battere ClustalW.
Vale la pena tenere a mente come si distingue dagli altri: MAFFT punta sulla trasformata di
Fourier, MUSCLE sul log-expectation e l'iterazione, T-Coffee e ProbCons sulla consistenza.
Sono trucchi diversi, tutti pensati per fare meglio del vecchio ClustalW.

KP.3.CoolFact: Scala a decine di migliaia di sequenze.
E qui il fatto pratico: proprio grazie all'approccio con la trasformata di Fourier, MAFFT
riesce ad allineare decine di migliaia di sequenze nelle sue modalità rapide. È oggi uno
degli allineatori preferiti per i dataset molto grandi, dalla filogenomica agli studi sui
virus.

# Question and Answer

Q. Cosa significa MAFFT?
A. *Multiple Alignment using Fast Fourier Transform*.

Q. Qual è l'idea distintiva di MAFFT?
A. Individuare le **regioni omologhe** in modo rapido con la **trasformata di Fourier
(FFT)**, poi raffinare iterativamente.

Q. Come fa la FFT ad applicarsi a delle sequenze proteiche?
A. Rappresentando ogni residuo con **proprietà fisico-chimiche** (volume, polarità), così da
poter trattare la sequenza come un segnale.

Q. Qual è il punto di forza pratico di MAFFT?
A. Un ottimo **compromesso velocità/accuratezza**, che lo rende adatto anche a **molte**
sequenze.

Q. Come distingui MAFFT da MUSCLE e da T-Coffee/ProbCons?
A. MAFFT = **FFT**; MUSCLE = log-expectation + iterazione; T-Coffee/ProbCons =
**consistenza**.
