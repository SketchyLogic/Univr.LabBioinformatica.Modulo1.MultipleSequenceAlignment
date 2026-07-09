---
tags:
  - TYPE__/Concept/Argument
  - PATH__/Bioinformatics/SequenceAnalysis
  - MODULE__/MultipleSequenceAlignment
  - EXAM_PREP
foundational: 4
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

# msa-uses-and-advantages

Perché costruire un [[multiple-sequence-alignment|MSA]] invece di limitarsi ad allineamenti
a coppie? Perché guardare **molte** sequenze insieme rende visibile ciò che una singola
coppia nasconde.

**Vantaggio chiave — più sensibile del pairwise.** Confrontando molte sequenze si vede
quali posizioni sono **conservate** in *tutta* la famiglia: il segnale evolutivo si somma e
si distinguono le omologie deboli dal rumore. Per questo il MSA è **più sensibile**
dell'allineamento a coppie nel rilevare parentele lontane, e sta alla base della
**costruzione di modelli strutturali per omologia** (homology modeling).

**Usi principali:**
- **Motivi e residui conservati** — l'output di **BLAST** può assumere la forma di un MSA,
  in cui si individuano subito residui conservati o **motivi** (es. un dominio).
- **Ricerca in database di MSA** — una singola query può essere cercata contro un database
  di famiglie (es. **Pfam**, fatto di [[profile-hmm|profile-HMM]]).
- **Analisi di popolazione** — in un MSA si confrontano i dati di molti individui/varianti.
- **Regioni regolatrici** — spesso identificabili perché conservate tra geni omologhi.
- **Filogenesi** — il MSA è l'**input** obbligato per costruire alberi (protdist/neighbor).

**Cosa rende un residuo utile in un MSA (feature conservate):**
- residui **strutturalmente critici**: **cisteine** che formano ponti disolfuro,
  **triptofani**, siti attivi e di legame per ligandi;
- **motivi** come un dominio **transmembrana**; strutture secondarie;
- regioni con **inserzioni/delezioni** propagate in parte della famiglia.

I principi valgono soprattutto per le proteine ma si estendono anche alle sequenze
nucleotidiche.

# TLDR

Il MSA è **più sensibile** del pairwise perché somma il segnale di molte sequenze: rende
visibili residui/motivi conservati, alimenta l'homology modeling e la ricerca in Pfam, e
fornisce l'input per gli alberi filogenetici.

# Recitation Anchors

- **Più sensibile del pairwise** → homology modeling
- Output **BLAST** come MSA → motivi/residui conservati
- Query vs **DB di MSA** (Pfam)
- Dati di **popolazione**; **regioni regolatrici**; input per **filogenesi**
- Conservati: **cisteine/ponti disolfuro**, **triptofani**, siti attivi, domini transmembrana, strutture secondarie
- Indel propagate in parte della famiglia

> [!Cool] Cool fact
> Il database **Pfam** — interamente costruito su allineamenti multipli trasformati in
> [[profile-hmm|profile-HMM]] — raggruppa milioni di sequenze proteiche in famiglie e
> **clan**, e nella release 35.0 copriva oltre **20.000** famiglie: un intero atlante delle
> proteine nato dagli MSA. [source](https://en.wikipedia.org/wiki/Pfam)

# Read aloud

KP.0.Concept: Perché non basta il pairwise.
La forza dell'allineamento multiplo è semplice: guardando molte sequenze insieme vedi quali
posizioni restano uguali in tutta la famiglia. Il segnale evolutivo si somma, e così riesci
a distinguere una parentela debole dal rumore molto meglio di quanto faresti confrontando
solo due sequenze alla volta. Per questo si dice che il multiplo è più sensibile del
pairwise.

KP.1.Connection: Modelli per omologia.
Questa sensibilità è ciò che rende il MSA la base per costruire modelli strutturali per
omologia: se riconosci residui conservati in comune con una proteina di struttura nota,
puoi trasferire quell'informazione alla tua sequenza.

KP.2.Procedure: A cosa serve nella pratica.
Gli usi sono tanti. L'output di BLAST può presentarsi come un allineamento multiplo, e lì
leggi subito i motivi conservati. Puoi cercare una tua sequenza contro un database di
famiglie come Pfam. Puoi analizzare i dati di una popolazione, trovare regioni regolatrici
conservate, e soprattutto usare l'allineamento come punto di partenza per costruire un
albero filogenetico.

KP.3.Concept: Quali residui contano.
Alcuni residui sono particolarmente informativi perché restano conservati: le cisteine che
formano ponti disolfuro, i triptofani, i siti attivi e di legame, o interi motivi come un
dominio transmembrana. E poi ci sono le inserzioni e delezioni che compaiono solo in una
parte della famiglia, e raccontano la sua storia evolutiva.

KP.4.CoolFact: Pfam, l'atlante nato dagli MSA.
E qui il fatto bello: il database Pfam è costruito interamente su allineamenti multipli
trasformati in modelli probabilistici, e organizza milioni di proteine in oltre ventimila
famiglie. È, in pratica, un intero atlante del mondo delle proteine nato dall'idea di
incolonnare sequenze omologhe.

# Question and Answer

Q. Perché il MSA è più sensibile dell'allineamento a coppie nel rilevare omologie?
A. Perché somma il segnale evolutivo di **molte** sequenze: le posizioni conservate in
tutta la famiglia emergono nettamente, distinguendo le parentele deboli dal rumore.

Q. Quale applicazione strutturale si appoggia direttamente su questa sensibilità?
A. La costruzione di **modelli per omologia** (homology modeling).

Q. In che forma può presentarsi l'output di BLAST, utile a leggere i motivi?
A. Nella forma di un **MSA**, in cui si vedono residui conservati e motivi.

Q. Cos'è un database di MSA contro cui cercare una query, citato a lezione?
A. **Pfam**, in cui ogni famiglia è un [[profile-hmm|profile-HMM]] costruito da un MSA.

Q. Cita due tipi di residui spesso altamente conservati e perché.
A. Le **cisteine** (formano ponti disolfuro che stabilizzano la struttura) e i
**triptofani**; anche siti attivi/di legame. Sono conservati perché strutturalmente o
funzionalmente critici.

Q. Perché il MSA è indispensabile alla filogenesi?
A. È l'**input**: da un buon allineamento si ricava la matrice delle distanze e quindi
l'albero (protdist/neighbor).

Q. I principi dell'MSA valgono solo per le proteine?
A. No: sono formulati sulle proteine ma valgono in generale anche per le sequenze
**nucleotidiche**.
