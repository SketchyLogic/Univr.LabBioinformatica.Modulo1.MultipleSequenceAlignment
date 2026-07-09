---
tags:
  - TYPE__/Concept/Procedure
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

# msa-benchmarking

Poiché non esiste un [[multiple-sequence-alignment|allineamento "corretto"]] unico e i
programmi danno risultati diversi, per **decidere quale usare** si ricorre al
**benchmarking**: si confronta l'MSA prodotto con **allineamenti di riferimento** affidabili.

**Strategia (3 passi):**
1. **Riferimenti a struttura nota.** Si usa un database di sequenze proteiche per cui la
   **struttura 3D è nota**: così si definiscono i "**veri**" omologhi in base a criteri
   **strutturali** (la struttura si conserva più della sequenza).
2. **Casi diversi.** Si fanno allineamenti con gruppi di proteine molto diversi — molto
   correlate, molto lontane, pochi/molti gap, inserzioni, outlier — per stressare i programmi.
3. **Confronto e scelta.** Si confrontano le risposte con i riferimenti e si sceglie il
   **miglior algoritmo per quel tipo di set**.

**Metriche.** Si misura quanto l'MSA riproduce il riferimento, tipicamente con lo **SP score**
(*sum-of-pairs*: frazione di **coppie** di residui allineate correttamente) e il **TC score**
(*total column*: frazione di **colonne** interamente corrette).

**Dataset:** **[[balibase|BAliBASE]]** (il principale), PREFAB, SABmark, HOMSTRAD.

> [!Summary] Conclusione del corso.
> Sui test, **[[probcons|ProbCons]]** (consistenza) dà i **migliori** risultati su BAliBASE,
> ma **[[muscle|MUSCLE]]** è estremamente **veloce e preciso**. **[[clustalw|ClustalW]]** è
> il più usato/facile, ma diversi programmi fanno meglio. **Non esiste IL programma
> migliore**: gli output variano, soprattutto su proteine divergenti o DNA.

> [!Info] Nota su SP/TC.
> La lezione L7 descrive la *strategia* di benchmarking e cita BAliBASE; i nomi **SP/TC score**
> sono integrati da conoscenza esterna standard (metriche classiche di valutazione MSA).

# TLDR

Il benchmarking sceglie l'allineatore confrontando l'MSA con riferimenti a struttura 3D nota,
su casi diversi, con metriche SP (coppie corrette) e TC (colonne corrette). Dataset: BAliBASE.
Conclusione: ProbCons più accurato, MUSCLE velocissimo, nessun programma è il migliore in
assoluto.

# Recitation Anchors

- Serve perché **non c'è** un allineamento corretto unico e i programmi divergono
- 3 passi: riferimenti a **struttura nota** → casi **diversi** → confronto/scelta
- "Veri" omologhi definiti su base **strutturale**
- Metriche: **SP** (sum-of-pairs, coppie) · **TC** (total column, colonne)
- Dataset: **BAliBASE**, PREFAB, SABmark, HOMSTRAD
- Conclusione: **ProbCons** accurato, **MUSCLE** veloce, **nessun** programma è il migliore

> [!Cool] Cool fact
> **BAliBASE**, il benchmark di riferimento, ha allineamenti verificati **manualmente** su
> base strutturale: costruirlo richiede un lavoro enorme di curazione umana, ed è per questo
> che gli allineamenti "veri" sono una risorsa preziosa e limitata.
> [source](https://en.wikipedia.org/wiki/BAliBASE)

# Read aloud

KP.0.Concept: Perché serve il benchmarking.
Abbiamo detto che non esiste un allineamento corretto con la maiuscola, e che programmi
diversi danno risposte diverse. Ma allora come scegli quale usare? La risposta è il
benchmarking: confronti l'allineamento che un programma produce con degli allineamenti di
riferimento, considerati affidabili.

KP.1.Procedure: La strategia in tre passi.
La strategia ha tre passi. Primo: costruisci o usi un database di proteine di cui conosci la
struttura tridimensionale, perché la struttura ti dice chi sono i veri omologhi, in modo più
affidabile della sequenza. Secondo: provi ad allineare tanti gruppi diversi di proteine,
alcune molto simili, altre lontane, con pochi o molti gap, con inserzioni, con outlier, per
mettere alla prova i programmi in ogni situazione. Terzo: confronti le risposte con i
riferimenti e scegli il programma migliore per quel tipo di dati.

KP.2.Numbers: Come si misura.
Per misurare quanto un allineamento assomiglia al riferimento si usano due punteggi. Il primo
è lo SP score, cioè la somma sulle coppie: quante coppie di residui sono state allineate
correttamente. Il secondo è il TC score, il total column: quante colonne sono interamente
corrette. Il dataset più noto per questo è BAliBASE.

KP.3.Connection: La conclusione del corso.
E la conclusione è chiara: nei test, ProbCons dà i risultati migliori su BAliBASE, MUSCLE è
allo stesso tempo velocissimo e preciso, mentre ClustalW resta il più usato e comodo ma è
ormai superato da diversi programmi. Il messaggio da portare a casa è che non esiste il
programma migliore in assoluto: dipende dai dati.

KP.4.CoolFact: I riferimenti sono fatti a mano.
E qui il fatto che fa riflettere: BAliBASE contiene allineamenti verificati a mano, sulla
base delle strutture. Costruirli richiede un lavoro enorme di curazione umana, ed è proprio
per questo che gli allineamenti veri di riferimento sono una risorsa tanto preziosa quanto
limitata.

# Question and Answer

Q. Perché è necessario il benchmarking degli allineatori?
A. Perché non esiste un allineamento corretto unico e i programmi danno **risultati diversi**:
serve un modo oggettivo per **confrontarli e scegliere**.

Q. Su cosa si basano gli allineamenti di riferimento "veri"?
A. Sulla **struttura 3D nota** (criteri strutturali), che si conserva più della sequenza.

Q. Quali sono i 3 passi della strategia di benchmarking?
A. (1) Database a struttura nota → veri omologhi; (2) allineare gruppi **diversi** di
proteine; (3) confrontare con i riferimenti e **scegliere** il migliore per quel set.

Q. Cosa misurano SP score e TC score?
A. **SP** (sum-of-pairs): frazione di **coppie** di residui allineate correttamente. **TC**
(total column): frazione di **colonne** interamente corrette.

Q. Cita il principale dataset di benchmarking (e altri).
A. **BAliBASE** (principale); anche PREFAB, SABmark, HOMSTRAD.

Q. Qual è la conclusione del corso sul "programma migliore"?
A. **Non esiste**: ProbCons è il più accurato su BAliBASE, MUSCLE è velocissimo e preciso,
ma gli output variano — dipende dai dati.
