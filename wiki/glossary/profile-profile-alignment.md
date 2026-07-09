---
tags:
  - TYPE__/Concept/Procedure
  - PATH__/Bioinformatics/SequenceAnalysis
  - MODULE__/MultipleSequenceAlignment
foundational: 3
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

# profile-profile-alignment

Nell'[[progressive-alignment|allineamento progressivo]], dopo i primi passi non si allineano
più due singole sequenze, ma due **gruppi** di sequenze già allineate (ciascun gruppo è un
**profilo**). L'**allineamento profilo-profilo** spiega come farlo.

**Come funziona.** Si usa **la stessa programmazione dinamica** dell'allineamento di due
sequenze (una matrice, un percorso ottimo), ma cambia il modo di calcolare lo **score** di
ogni cella:

$$ S_{ij} = \frac{1}{|R_i|\,|C_j|} \sum_{a \in R_i} \sum_{b \in C_j} s(a, b) $$

lo score $S_{ij}$ è la **media** dei punteggi $s(a,b)$ (da una matrice come **BLOSUM62**)
ottenuti confrontando **tutte le possibili coppie** di amminoacidi tra la colonna $i$ del
primo profilo e la colonna $j$ del secondo. Calcolata l'intera matrice, si ricava il
**percorso** che unisce gli score più alti — esattamente come nell'allineamento a coppie.

Le **indel già presenti** nei profili **restano fisse**
([[once-a-gap-always-a-gap|"un gap è per sempre"]]): l'allineamento profilo-profilo aggiunge
al più **nuove** colonne di gap, non riapre quelle vecchie.

# TLDR

Per unire due gruppi già allineati (profili) si usa la stessa DP di due sequenze, ma lo
score di ogni cella è la **media** dei punteggi (es. BLOSUM62) su **tutte le coppie** di
residui delle due colonne; le indel preesistenti restano fisse.

# Recitation Anchors

- Dopo i primi passi si allineano **profili** (gruppi), non singole sequenze
- Stessa **programmazione dinamica** dei due-sequenze
- Score cella = **media** su **tutte le coppie** di a.a. (es. **BLOSUM62**)
- Poi **percorso** che unisce gli score più alti
- Indel preesistenti **fisse**; si aggiungono solo nuove colonne di gap

> [!Cool] Cool fact
> Rappresentare un gruppo di sequenze con un **profilo** — un vettore di frequenze per
> colonna — è l'idea, dovuta a **Gribskov** nel 1987, che ha fatto da ponte tra
> l'allineamento e i modelli probabilistici: dal profilo "medio" ai
> [[profile-hmm|profile-HMM]] di Pfam il passo è breve.
> [source](https://en.wikipedia.org/wiki/Position_weight_matrix)

# Read aloud

KP.0.Definition: Dal due-sequenze al profilo.
Nell'allineamento progressivo, dopo i primi passi non hai più due singole sequenze da
allineare, ma due gruppi di sequenze già incolonnate. Ogni gruppo si chiama profilo, e il
problema diventa: come allineo un profilo con un altro profilo?

KP.1.Procedure: La stessa griglia, uno score diverso.
La bella notizia è che usi esattamente la stessa programmazione dinamica di quando allinei
due sequenze: costruisci una matrice e cerchi il percorso migliore. L'unica cosa che cambia
è come calcoli il punteggio di ogni casella. Invece di confrontare due singoli amminoacidi,
prendi la colonna di un profilo e la colonna dell'altro, confronti tutte le coppie possibili
di amminoacidi tra le due colonne, leggi ogni punteggio da una matrice come BLOSUM62, e fai
la media. Quel valore medio è lo score della casella.

KP.2.Procedure: Il percorso e i gap fissi.
Una volta riempita tutta la matrice, trovi il cammino che collega gli score più alti,
proprio come nell'allineamento a coppie. E ricorda: le indel già presenti nei due profili
restano dove sono. L'allineamento profilo-profilo può aggiungere nuove colonne di gap, ma
non riapre quelle vecchie.

KP.3.CoolFact: Il ponte verso i modelli probabilistici.
E qui il fatto elegante: rappresentare un gruppo di sequenze con un profilo, cioè con le
frequenze dei residui colonna per colonna, è l'idea di Gribskov del 1987 che ha fatto da
ponte tra l'allineamento e i modelli probabilistici. Dal profilo medio ai profile-HMM di
Pfam il passo è davvero breve.

# Question and Answer

Q. Cos'è un "profilo" in questo contesto?
A. Un **gruppo di sequenze già allineate**, trattato come un'unità nell'allineamento
progressivo.

Q. Come si calcola lo score di una cella nell'allineamento profilo-profilo?
A. Come la **media** dei punteggi (es. BLOSUM62) su **tutte le coppie** di amminoacidi tra
la colonna di un profilo e la colonna dell'altro.

Q. Quale algoritmo di base si riusa per allineare due profili?
A. La stessa **programmazione dinamica** dell'allineamento di due sequenze (matrice +
percorso ottimo).

Q. Cosa succede alle indel già presenti nei profili?
A. **Restano fisse** ([[once-a-gap-always-a-gap|"un gap è per sempre"]]); si aggiungono
semmai nuove colonne di gap.

Q. Da quale matrice si leggono i punteggi $s(a,b)$ nell'esempio del corso?
A. Da **BLOSUM62**.

Q. In cosa questo passo è identico all'allineamento a coppie e in cosa differisce?
A. **Identico**: matrice DP + ricerca del percorso ottimo. **Diverso**: lo score di cella è
una media su gruppi di residui, non il confronto di due singoli a.a.
