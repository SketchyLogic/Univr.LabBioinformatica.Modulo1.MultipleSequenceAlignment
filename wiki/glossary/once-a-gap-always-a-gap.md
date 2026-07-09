---
tags:
  - TYPE__/Concept/Argument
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

# once-a-gap-always-a-gap

**"Un gap è per sempre"** (*once a gap, always a gap*) è la **regola** dell'
[[progressive-alignment|allineamento progressivo]]: una volta che un gap (indel) è stato
introdotto in un passo, nei passi **successivi resta fisso** e non viene più rimosso o
spostato.

**Perché.** I gap vengono spesso aggiunti presto, tra le **prime due sequenze** (le più
vicine). Cambiare in seguito quella scelta iniziale significherebbe dare **più peso**, nella
ricostruzione dell'evoluzione della famiglia, a sequenze **più distanti** e meno affidabili.
Mantenere il gap iniziale equivale a credere che **quell'evento** (osservato tra le sequenze
più simili) sia il **più affidabile**: perciò, quando serve un nuovo gap, prima si guarda
**dove ce ne sono già** e solo dopo si considerano altre posizioni.

> [!Caution] È il volto operativo del difetto greedy.
> Questa regola rende l'allineamento veloce ma **irreversibile**: un gap messo male
> all'inizio (magari a causa di un [[guide-tree|albero guida]] imperfetto) **si propaga** in
> tutto l'MSA. È esattamente ciò che i metodi
> [[iterative-alignment-methods|iterativi]] correggono, ri-aprendo e rivedendo gli
> allineamenti già fatti.

# TLDR

"Un gap è per sempre": nell'allineamento progressivo le indel introdotte in un passo restano
fisse in quelli successivi. Ha senso perché i gap tra le sequenze più simili sono i più
affidabili, ma è anche il motivo per cui gli errori iniziali si propagano.

# Recitation Anchors

- Gap introdotto una volta → **fisso** nei passi seguenti
- Gap posti presto, tra le **prime due** (più simili) sequenze
- Rivederli darebbe peso a sequenze **distanti/inaffidabili**
- Nuovo gap: prima **dove ce ne sono già**, poi altrove
- Volto operativo del difetto **greedy** → errori si **propagano**
- Corretto dai metodi **iterativi**

> [!Cool] Cool fact
> La regola è un'euristica, non una verità biologica: benchmark come **BAliBASE** mostrano
> che riaprire i gap già posti — cioè **violare** "un gap è per sempre" con il raffinamento
> iterativo — è proprio ciò che permette a MUSCLE e MAFFT di **battere** ClustalW in
> accuratezza. [source](https://en.wikipedia.org/wiki/Multiple_sequence_alignment)

# Read aloud

KP.0.Definition: Cosa dice la regola.
"Un gap è per sempre" è la regola d'oro dell'allineamento progressivo. Vuol dire che quando
introduci un gaps, un trattino, in un certo passo, quel gaps in tutti i passi successivi
resta lì, fisso: non lo togli e non lo sposti più.

KP.1.Concept: Perché fissarli.
Il motivo è sottile. I gap vengono aggiunti presto, di solito tra le prime due sequenze, che
sono anche le più simili e quindi le più affidabili. Se dopo cambiassi quella scelta, staresti
dando più importanza a sequenze più lontane, di cui ti fidi di meno. Tenere fermo il gaps
iniziale significa credere che quell'evento evolutivo, osservato tra le sequenze gemelle, sia
il più solido. Perciò quando serve un nuovo gaps, prima guardi dove ce ne sono già, e solo
dopo consideri altre posizioni.

KP.2.Connection: Il rovescio della medaglia.
Questa regola rende l'allineamento veloce, ma anche irreversibile. Se un gaps finisce nel
posto sbagliato all'inizio, magari per colpa di un albero guida imperfetto, quell'errore si
propaga per tutto l'allineamento. È il volto concreto del difetto greedy del progressivo.

KP.3.CoolFact: Violarla conviene.
E qui la cosa interessante: questa regola è un'euristica, non una legge di natura. I test di
benchmark mostrano che riaprire i gap già messi, cioè violare "un gap è per sempre" con il
raffinamento iterativo, è proprio ciò che permette a programmi come MUSCLE e MAFFT di battere
ClustalW in accuratezza.

# Question and Answer

Q. Cosa afferma la regola "un gap è per sempre"?
A. Che un gap introdotto in un passo dell'allineamento progressivo **resta fisso** nei passi
successivi.

Q. In quale fase/tra quali sequenze vengono tipicamente introdotti i primi gap?
A. Presto, tra le **prime due sequenze**, cioè le più **simili/vicine**.

Q. Perché non conviene rivedere un gap già posto?
A. Perché darebbe **più peso** a sequenze più distanti e meno affidabili nella ricostruzione
dell'evoluzione della famiglia.

Q. Quando serve un nuovo gap, dove si guarda per primo?
A. Dove **esistono già** gap; solo dopo si valutano altre posizioni.

Q. Di quale difetto generale è manifestazione questa regola?
A. Del carattere **greedy** dell'allineamento progressivo: le scelte iniziali sono
irreversibili e gli errori si propagano.

Q. Quali metodi "violano" utilmente la regola e come?
A. I metodi **iterativi** (MUSCLE, MAFFT): riaprono e **ri-allineano** gli allineamenti già
fatti finché il punteggio migliora.
