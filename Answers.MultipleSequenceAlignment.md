# Multiple Sequence Alignment — Domande e risposte d'esame

Banca di domande sull'**allineamento multiplo di sequenze (MSA)**: ClustalW,
metodi alternativi (MUSCLE, MAFFT, T-Coffee, ProbCons), benchmarking, HMM di famiglia.

> [!Info] Il vault `MultipleSequenceAlignment` non ha ancora glossary: le risposte sono integrate dalla lezione L7 (`raw/Teoria_L7_-MULTIPLE_SEQ_ALIGN.pdf`) e da conoscenza esterna standard (ClustalW, HMMER/Pfam, ProbCons).

---

## D. Spiegare l'algoritmo di ClustalW e il benchmarking negli allineamenti multipli.
**Fonti:** 28 Lug 2011 (scritta, q3)

Un **MSA** allinea contemporaneamente ≥3 sequenze: l'ottimo con programmazione dinamica
esatta costerebbe $O(L^N)$ (esplode con il numero $N$ di sequenze), quindi si usano
**euristiche progressive**.

**ClustalW** è il capostipite dell'**allineamento progressivo**, in **3 fasi**:
1. **Allineamenti a coppie** di tutte le sequenze → matrice delle **distanze**.
2. Dalla matrice si costruisce un **albero guida** (*guide tree*) con **Neighbor-Joining**:
   ordina le sequenze dalla più simile alla più distante.
3. **Allineamento progressivo**: si allineano le sequenze **seguendo l'albero**, dalle più
   vicine alle più lontane, unendo via via allineamenti in profili ("*once a gap, always a
   gap*"). La "W" indica i miglioramenti: **pesi** sulle sequenze (per non far dominare
   gruppi sovra-rappresentati), **penalità di gap posizione-specifiche** e scelta
   dinamica della **matrice** in base alla divergenza.

**Limite**: è **greedy** — gli errori commessi presto (sequenze vicine) si **propagano** e
non si correggono più.

**Benchmarking**: per valutare la qualità di un MSA si confronta l'allineamento prodotto
con **allineamenti di riferimento** costruiti su base **strutturale** (dataset come
**BAliBASE**, **PREFAB**, **SABmark**, **HOMSTRAD**). Le metriche tipiche sono lo
**SP score** (*sum-of-pairs*: frazione di coppie di residui allineate correttamente) e il
**TC score** (*total column*: frazione di colonne interamente corrette). Serve per
confrontare oggettivamente i diversi programmi.

---

## D. Citare due metodi alternativi a ClustalW: in cosa differiscono e in che modo lo migliorano?
**Fonti:** 27 Feb 2012 (scritta, q2)

Il difetto di ClustalW è la natura **greedy** dell'allineamento progressivo (gli errori
iniziali si propagano). I metodi più recenti lo migliorano in due modi principali —
**raffinamento iterativo** e **consistenza**:

- **MUSCLE** (*MUltiple Sequence Comparison by Log-Expectation*) — progressivo **+
  raffinamento iterativo**: dopo un primo allineamento rapido, ricostruisce l'albero e
  **ri-allinea ripetutamente** sotto-gruppi finché il punteggio migliora. Più **veloce e
  accurato** di ClustalW.
- **T-Coffee** (*Tree-based Consistency Objective Function*) — **consistency-based**:
  costruisce una **libreria** di allineamenti a coppie (locali + globali) e allinea in modo
  da essere **coerente con tutte** le altre sequenze, non solo con la coppia corrente →
  riduce gli errori del progressivo puro (più accurato, più lento).

Alternative equivalenti citabili: **MAFFT** (allineamento rapido basato su **FFT** +
raffinamento iterativo, ottimo compromesso velocità/accuratezza) e **ProbCons**
(consistenza **probabilistica** via pair-HMM). In generale migliorano ClustalW perché
**non si affidano a un singolo passaggio greedy**: iterano e/o usano l'informazione di
*tutte* le sequenze per guidare ogni allineamento.

---

## D. Discutere il concetto di HMM in generale, in Pfam e in ProbCons.
**Fonti:** 24 Nov 2011 (scritta, q4)

Un **HMM** (*Hidden Markov Model*) è un modello probabilistico a **stati nascosti**: il
sistema passa da uno stato all'altro con **probabilità di transizione** e ciascuno stato
**emette** simboli con **probabilità di emissione**. In bioinformatica si usa il
**profile-HMM**, con tre tipi di stato — **Match** (posizione conservata), **Insert**
(inserzioni) e **Delete** (delezioni) — che modella un'intera **famiglia** di sequenze
catturandone il pattern di conservazione posizione per posizione (più espressivo di una
matrice fissa PAM/BLOSUM).

- **In Pfam**: ogni **famiglia/dominio** proteico è rappresentato da un **profile-HMM**
  costruito (con **HMMER**) da un **allineamento seed** curato. L'HMM serve poi a
  **cercare e classificare** nuove sequenze: se una sequenza "matcha" il modello con
  buon punteggio, appartiene a quella famiglia.
- **In ProbCons**: usa un **pair-HMM** per calcolare, per ogni coppia di residui, la
  **probabilità a posteriori** di essere allineati; applica poi una **trasformazione di
  consistenza** (usando le altre sequenze) e costruisce l'MSA massimizzando queste
  probabilità → uno degli allineatori più **accurati**.

In sintesi: l'HMM è lo **stesso strumento probabilistico** usato per due scopi — in Pfam
per **rappresentare/cercare** famiglie, in ProbCons per **guidare** l'allineamento
multiplo.

---

## D. (Laboratorio) Cosa fa MAFFT? Cosa fa MUSCLE? A cosa serve ClustalW nell'esercizio?
**Fonti:** 24 Nov 2011 · 27 Feb 2012 · 2 Feb 2012 (lab, mobyle.pasteur.fr) · 26 Set 2011 · 28 Lug 2011 (lab, clustalw)

Sono tutti programmi di **allineamento multiplo**, usati come **primo passo** prima di
costruire un albero filogenetico (l'MSA è l'input di protdist/neighbor).

- **MAFFT** — allineatore multiplo **veloce** che individua le regioni omologhe con la
  **trasformata di Fourier** (FFT) e raffina iterativamente; buon compromesso
  velocità/accuratezza, adatto anche a molte sequenze.
- **MUSCLE** — allineatore multiplo **progressivo + iterativo**: rapido e accurato,
  alternativa diretta a ClustalW.
- **ClustalW** — allineatore progressivo classico (vedi sopra); nei lab si usa via web
  (EBI/altri link) per allineare le sequenze scaricate (es. da HomoloGene/UniProt) e poi
  osservare regioni conservate, inserzioni, posizioni di motivi.

L'esito pratico (dove si conserva un motivo, quante inserzioni, quali sequenze più simili)
si legge **direttamente dall'allineamento** prodotto.

> [!Caution] Richiede l'esecuzione live dello strumento; l'allineamento esatto dipende dalle sequenze e dai parametri usati nella sessione.
