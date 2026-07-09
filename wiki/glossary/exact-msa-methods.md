---
tags:
  - TYPE__/Concept/Argument
  - PATH__/Bioinformatics/SequenceAnalysis
  - MODULE__/MultipleSequenceAlignment
  - EXAM_PREP
foundational: 3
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

# exact-msa-methods

I **metodi esatti** estendono all'allineamento multiplo la **programmazione dinamica**
usata per l'allineamento a coppie ([[needleman-wunsch|Needleman–Wunsch]]). Il problema è
che il costo **esplode** con il numero di sequenze.

# Argument

- Per **due** sequenze di lunghezza $L$, Needleman–Wunsch riempie una matrice
  bidimensionale $L \times L$: costo $\approx O(L^2)$.
- Per **$N$** sequenze servirebbe una matrice a **$N$ dimensioni**: ogni cella dipende dai
  $2^N - 1$ vicini, e il numero di celle è $\approx L^N$. Il costo diventa quindi
  **$O(L^N)$** — **esponenziale nel numero di sequenze**.
- Conseguenza pratica: non esistono soluzioni efficienti, e **già con ~5 sequenze** il
  tempo di calcolo è **eccessivo**. L'ottimo globale esatto è quindi intrattabile per casi
  reali (decine o centinaia di sequenze).

Da qui la scelta obbligata: rinunciare all'ottimo garantito e usare **metodi euristici** —
[[progressive-alignment|progressivi]] (ClustalW), [[iterative-alignment-methods|iterativi]]
(MUSCLE), [[consistency-based-alignment|basati sulla consistenza]] (ProbCons) — che danno
una soluzione *molto buona* in tempo ragionevole.

> [!Hint] L'idea da ricordare.
> Il pairwise è $O(L^2)$; il multiplo esatto è $O(L^N)$. È l'esponente $N$ (numero di
> sequenze) a rendere il problema intrattabile → si passa alle euristiche.

# TLDR

Estendere la programmazione dinamica a $N$ sequenze costa $O(L^N)$, esponenziale nel numero
di sequenze: già con ~5 il tempo è proibitivo, perciò l'ottimo esatto è abbandonato in
favore di euristiche (progressive, iterative, consistency-based).

# Recitation Anchors

- Pairwise DP = $O(L^2)$ (matrice 2D)
- Multiplo esatto = **$O(L^N)$** (ipercubo a $N$ dimensioni) → **esponenziale in $N$**
- Già con **~5 sequenze** il tempo è eccessivo
- Ogni cella dipende da $2^N-1$ vicini
- Soluzione: **euristiche** (progressive / iterative / consistency-based)

> [!Cool] Cool fact
> Trovare l'**ottimo esatto** di un allineamento multiplo sotto il criterio *sum-of-pairs*
> è un problema **NP-completo** (Wang & Jiang, 1994): non è solo lento, è proprio nella
> classe dei problemi per cui non si conosce alcun algoritmo efficiente.
> [source](https://en.wikipedia.org/wiki/Multiple_sequence_alignment)

# Read aloud

KP.0.Concept: Il punto di partenza è il pairwise.
Per allineare due sequenze usiamo la programmazione dinamica: riempiamo una griglia
grande quanto la lunghezza di una sequenza per quella dell'altra, e il costo cresce come
il quadrato della lunghezza. Funziona benissimo per due sequenze.

KP.1.Concept: Con più sequenze la griglia diventa un ipercubo.
Il problema nasce quando le sequenze diventano tre, quattro, cinque. La griglia non è più
un quadrato ma un cubo, e poi un ipercubo con tante dimensioni quante sono le sequenze. Il
numero di caselle da riempire cresce come la lunghezza elevata al numero di sequenze: una
crescita esponenziale.

KP.2.Numbers: Già cinque sequenze sono troppe.
In pratica questo significa che non esistono soluzioni efficienti, e bastano circa cinque
sequenze perché il tempo di calcolo diventi eccessivo. L'allineamento multiplo esatto e
ottimale è quindi fuori portata per i casi reali, dove le sequenze sono decine o centinaia.

KP.3.Connection: Da qui nascono le euristiche.
Ecco perché rinunciamo all'ottimo garantito e passiamo ai metodi euristici: i progressivi
come ClustalW, gli iterativi come MUSCLE, quelli basati sulla consistenza come ProbCons.
Danno una soluzione molto buona in un tempo ragionevole, che è ciò che ci serve davvero.

KP.4.CoolFact: È un problema NP-completo.
E il fatto notevole è che non si tratta solo di lentezza: trovare l'allineamento multiplo
ottimale, sotto il criterio della somma delle coppie, è un problema NP-completo. Appartiene
cioè a quella famiglia di problemi per cui nessuno conosce un algoritmo davvero efficiente.

# Question and Answer

Q. Qual è il costo della programmazione dinamica per allineare due sequenze di lunghezza $L$?
A. Circa $O(L^2)$ — si riempie una matrice $L \times L$.

Q. E per $N$ sequenze con il metodo esatto? Perché?
A. Circa $O(L^N)$: serve un ipercubo a $N$ dimensioni con $\sim L^N$ celle → costo
**esponenziale nel numero di sequenze**.

Q. Qual è il parametro che fa esplodere il costo, la lunghezza o il numero di sequenze?
A. Il **numero di sequenze** $N$, perché compare all'**esponente**.

Q. A partire da quante sequenze il metodo esatto diventa già impraticabile?
A. Attorno a **5**.

Q. Da un punto di vista di teoria della complessità, come si classifica l'MSA ottimale
(sum-of-pairs)?
A. È **NP-completo**.

Q. Qual è la conseguenza diretta dell'intrattabilità dei metodi esatti?
A. Si adottano **euristiche** (progressive, iterative, consistency-based) che rinunciano
all'ottimo garantito in cambio di tempi ragionevoli.
