---
tags:
  - TYPE__/Concept/Definition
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

# multiple-sequence-alignment

Un **allineamento multiplo di sequenze (MSA)** è una collezione di **tre o più** sequenze
proteiche (o nucleotidiche) allineate — parzialmente o completamente — in modo che i
**residui omologhi** finiscano **incolonnati** lungo tutta la lunghezza delle sequenze.

L'incolonnamento esprime un'**ipotesi di omologia** in due sensi complementari:

- **Evolutivo**: i residui in una stessa colonna discendono da un residuo ancestrale
  comune (sono legati da mutazioni, inserzioni, delezioni).
- **Strutturale**: gli stessi residui occupano posizioni **corrispondenti** nella
  struttura tridimensionale delle proteine.

Un [[gap]] (trattino `-`) in una colonna segnala un'**inserzione/delezione** (indel)
avvenuta in una parte della famiglia.

> [!Caution] Non esiste "l'allineamento corretto".
> Per una famiglia di proteine non c'è **un unico** MSA giusto: le sequenze evolvono e le
> strutture 3D corrispondenti evolvono anch'esse, seppur **più lentamente**. Individuare
> quali residui si sovrappongono davvero nello spazio può essere difficile — programmi
> diversi danno spesso colonne diverse (vedi [[msa-benchmarking]]).

Il MSA è il **punto di partenza** di molte analisi: rilevamento di regioni conservate e
[[msa-uses-and-advantages|motivi]], modelli per omologia, e — allineando prima e
costruendo poi un albero — la **filogenesi**. Poiché il calcolo esatto è intrattabile
(vedi [[exact-msa-methods]]), in pratica si usano **euristiche** come [[progressive-alignment|l'allineamento progressivo]].

# TLDR

Un MSA allinea ≥3 sequenze incolonnando i residui **omologhi** (in senso evolutivo *e*
strutturale); non ne esiste uno solo "corretto", ed è la base per motivi conservati,
modelli per omologia e alberi filogenetici.

# Recitation Anchors

- **≥ 3 sequenze**, proteine o nucleotidi, residui omologhi **in colonna**
- Omologia in **due sensi**: **evolutivo** (ancestrale comune) + **strutturale** (stessa posizione 3D)
- **Gap** = indel in parte della famiglia
- **Nessun** allineamento unico "corretto"; le strutture evolvono più lente delle sequenze
- Base per: motivi/regioni conservate, [[msa-uses-and-advantages|homology modeling, Pfam]], filogenesi
- Calcolo esatto intrattabile → **euristiche** ([[progressive-alignment]])

> [!Cool] Cool fact
> Due proteine con solo il **~30% di identità di sequenza** hanno tipicamente circa il
> **50% dei residui strutturalmente sovrapponibili**: la struttura si conserva molto più
> a lungo della sequenza, ed è il motivo per cui gli allineamenti "veri" di riferimento si
> costruiscono su base **strutturale**. [source](https://en.wikipedia.org/wiki/Sequence_alignment)

# Read aloud

KP.0.Definition: Cos'è un allineamento multiplo.
Un allineamento multiplo di sequenze, o MSA, è semplicemente il mettere una accanto
all'altra tre o più sequenze — di proteine o di DNA — in modo che i residui che
corrispondono tra loro finiscano nella stessa colonna. È come incolonnare tre frasi che
raccontano la stessa storia con parole leggermente diverse, così che le parole "gemelle"
stiano una sopra l'altra.

KP.1.Concept: Perché incolonnare — la doppia omologia.
Quando due residui stanno nella stessa colonna stiamo facendo un'ipotesi: che discendano
dallo stesso residuo antenato, e che occupino la stessa posizione nella struttura
tridimensionale della proteina. Il primo senso è evolutivo, il secondo è strutturale, e i
due normalmente vanno d'accordo. Dove manca un residuo mettiamo un trattino, un gap, che
segnala che in quel ramo della famiglia c'è stata un'inserzione o una delezione.

KP.2.Concept: Non c'è un allineamento perfetto.
Attenzione a un punto importante: per una famiglia di proteine non esiste l'allineamento
giusto con la maiuscola. Le sequenze cambiano nel tempo, e anche le strutture cambiano,
solo più lentamente. Perciò capire quali residui si sovrappongono davvero nello spazio è
difficile, e programmi diversi possono darti colonne diverse.

KP.3.Connection: A cosa serve.
Una volta incolonnate le sequenze puoi leggere subito le regioni conservate, i motivi, e
usare l'allineamento come base per costruire modelli strutturali per omologia o alberi
filogenetici. È il primo mattone di tantissime analisi.

KP.4.CoolFact: La struttura dura più della sequenza.
E qui c'è il fatto sorprendente: bastano circa il trenta per cento di identità di sequenza
perché due proteine abbiano già circa la metà dei residui sovrapponibili nella struttura.
La forma tridimensionale resiste al tempo molto più della sequenza — ed è proprio per
questo che gli allineamenti "veri" di riferimento si costruiscono guardando le strutture.

# Question and Answer

Q. Quante sequenze servono, come minimo, perché si parli di allineamento *multiplo*?
A. Tre. Con due sequenze si parla di allineamento a coppie (pairwise).

Q. In che due sensi i residui di una stessa colonna sono "omologhi"?
A. In senso **evolutivo** (discendono da un residuo ancestrale comune) e in senso
**strutturale** (occupano posizioni corrispondenti nella struttura 3D).

Q. Cosa rappresenta un gap in una colonna dell'MSA?
A. Un evento di **inserzione o delezione** (indel) avvenuto in una parte della famiglia.

Q. Perché si dice che non esiste "l'allineamento corretto" per una famiglia?
A. Perché sequenze e strutture evolvono (le strutture più lentamente), e stabilire quali
residui si sovrappongano davvero nello spazio è ambiguo: programmi diversi producono
allineamenti diversi.

Q. Cosa evolve più lentamente, la sequenza o la struttura 3D? Con quale conseguenza pratica?
A. La **struttura**. Di conseguenza gli allineamenti di riferimento affidabili si basano
sulla somiglianza **strutturale**, non solo su quella di sequenza.

Q. A che percentuale di residui strutturalmente sovrapponibili corrisponde, all'incirca,
un 30% di identità di sequenza?
A. Circa il **50%**.

Q. Perché in pratica non si calcola l'MSA in modo esatto?
A. Perché il costo cresce **esponenzialmente** col numero di sequenze (vedi
[[exact-msa-methods]]); si ricorre a euristiche come l'allineamento progressivo.
