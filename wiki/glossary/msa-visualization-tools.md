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

# msa-visualization-tools

Una volta prodotto un [[multiple-sequence-alignment|MSA]], servono strumenti per
**visualizzarlo, rielaborarlo e interpretarlo**. I due citati a lezione:

**JalView** (`jalview.org`) — editor/visualizzatore di allineamenti multipli. Permette di
guardare le colonne conservate, ricolorare per proprietà, e si interfaccia con altri
strumenti: **predittori di struttura secondaria**, **UniProt**, costruzione di **alberi**,
visualizzazione di **strutture 3D**. È un ambiente pratico per lavorare sull'allineamento
dopo averlo generato.

**WebLogo** (`weblogo.berkeley.edu`) — genera un **sequence logo**: una rappresentazione
grafica compatta dell'MSA in cui, colonna per colonna, si impilano le lettere degli
amminoacidi/nucleotidi con **altezza proporzionale alla loro frequenza/conservazione**. Un
colpo d'occhio mostra subito quali posizioni sono conservate (lettera alta e dominante) e
quali variabili (lettere basse e mescolate).

> [!Hint] Due funzioni diverse.
> **JalView** = *editare e ispezionare* l'allineamento (colonne, colori, collegamenti).
> **WebLogo** = *riassumere* l'allineamento in un'immagine di conservazione (il sequence
> logo).

# TLDR

Dopo aver prodotto un MSA si usano tool per visualizzarlo: JalView (editor/visualizzatore,
interfacciato a struttura secondaria, UniProt, alberi) e WebLogo (genera sequence logo con
altezza delle lettere proporzionale alla conservazione per colonna).

# Recitation Anchors

- **JalView** = editor/visualizzatore MSA; interfacciato a struttura secondaria, UniProt, alberi, strutture 3D
- **WebLogo** = **sequence logo**: lettere impilate per colonna, **altezza ∝ conservazione**
- JalView *edita/ispeziona*; WebLogo *riassume* la conservazione

> [!Cool] Cool fact
> Nel **sequence logo** l'altezza di ogni colonna misura l'**informazione** in **bit**: fino
> a $\log_2 20 \approx 4.3$ bit per una colonna proteica perfettamente conservata (un solo
> amminoacido possibile su 20). È teoria dell'informazione applicata alla conservazione.
> [source](https://en.wikipedia.org/wiki/Sequence_logo)

# Read aloud

KP.0.Definition: A cosa servono questi strumenti.
Una volta che hai prodotto un allineamento multiplo, ti serve un modo per guardarlo,
modificarlo e capirlo. A lezione se ne citano due, con funzioni diverse.

KP.1.Concept: JalView.
Il primo è JalView. È un editor e visualizzatore di allineamenti: puoi osservare le colonne
conservate, ricolorare i residui per proprietà, e collegarti ad altri strumenti, come i
predittori di struttura secondaria, il database UniProt, la costruzione di alberi e la
visualizzazione delle strutture tridimensionali. È l'ambiente in cui lavori sull'allineamento
dopo averlo generato.

KP.2.Concept: WebLogo.
Il secondo è WebLogo, che serve a un'altra cosa: riassumere l'allineamento in un'unica
immagine, chiamata sequence logo. Colonna per colonna, impila le lettere degli amminoacidi,
e l'altezza di ogni lettera è proporzionale a quanto è frequente e conservata in quella
posizione. Con un colpo d'occhio vedi subito quali posizioni sono rigidamente conservate,
con una lettera alta e dominante, e quali sono variabili, con tante lettere basse e
mescolate.

KP.3.CoolFact: L'altezza misura informazione in bit.
E qui il dettaglio elegante: nel sequence logo l'altezza di una colonna non è arbitraria,
misura l'informazione in bit. Una colonna proteica perfettamente conservata, dove è
possibile un solo amminoacido su venti, vale circa quattro virgola tre bit. È teoria
dell'informazione applicata alla conservazione delle sequenze.

# Question and Answer

Q. A cosa serve JalView?
A. A **visualizzare ed editare** un MSA; si interfaccia con predittori di struttura
secondaria, UniProt, costruzione di alberi e visualizzatori di struttura.

Q. Cosa produce WebLogo?
A. Un **sequence logo**: rappresentazione grafica dell'MSA con lettere impilate per colonna.

Q. Nel sequence logo, cosa indica l'altezza delle lettere?
A. La **frequenza/conservazione** del residuo in quella colonna (formalmente, l'informazione
in bit).

Q. Che differenza c'è, in funzione, tra JalView e WebLogo?
A. JalView serve a **editare/ispezionare** l'allineamento; WebLogo a **riassumerne** la
conservazione in un'immagine.

Q. In un sequence logo, come distingui una colonna conservata da una variabile?
A. Conservata = **una lettera alta e dominante**; variabile = **più lettere basse** e
mescolate.
