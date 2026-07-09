---
tags:
  - TYPE__/Concept/Model
  - PATH__/Bioinformatics/SequenceAnalysis
  - MODULE__/MultipleSequenceAlignment
foundational: 2
prereqs: 3
density: 2
value: 3
CreatedAt: 2026-07-09
LastUpdateAt: 2026-07-09
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# expresso-structure-based-alignment

I metodi **basati sulla struttura** costruiscono l'MSA usando anche l'informazione della
**struttura 3D** delle proteine, non solo la sequenza. **Expresso** è la modalità
strutturale di [[t-coffee|T-Coffee]].

**Idea.** La struttura si conserva **più a lungo** della sequenza
([[multiple-sequence-alignment|30% identità ≈ 50% residui sovrapponibili]]): quindi, quando
sono note le strutture (dal **PDB**), allineare guardando alla forma 3D dà colonne **più
affidabili** di quelle basate sulla sola sequenza — soprattutto per proteine **divergenti**,
dove i metodi di sequenza faticano.

**Come lavora Expresso (concetto).** Per ogni sequenza cerca **strutture omologhe** note nel
PDB, poi usa **allineamenti strutturali** a coppie come **vincoli** nella libreria di
consistenza di T-Coffee. In pratica: la consistenza di T-Coffee, ma con vincoli **di
struttura** invece che di sola sequenza.

**Quando usarlo.** Se le tue proteine hanno una **struttura 3D nota**, usala per giudicare e
guidare l'allineamento (la lezione suggerisce di provare `tcoffee.org` → Expresso).

> [!Hint] Perché la struttura aiuta.
> Due residui possono avere sequenza diversa ma occupare la **stessa posizione 3D**: solo la
> struttura lo rivela. Ecco perché gli allineamenti di **riferimento** dei benchmark
> ([[balibase|BAliBASE]]) sono costruiti su base strutturale.

# TLDR

Expresso è la modalità strutturale di T-Coffee: recupera strutture 3D omologhe dal PDB e le
usa come vincoli nella libreria di consistenza, così da allineare in base alla forma (che si
conserva più della sequenza). Utile per proteine divergenti con struttura nota.

# Recitation Anchors

- Usa la **struttura 3D** (PDB), non solo la sequenza
- **Expresso** = modalità strutturale di [[t-coffee|T-Coffee]]
- Struttura conservata più della sequenza → colonne più affidabili (proteine **divergenti**)
- Recupera strutture omologhe → **vincoli strutturali** nella libreria di consistenza
- Allineamenti di riferimento dei benchmark = **strutturali**

> [!Cool] Cool fact
> Expresso recupera **automaticamente** le strutture dal PDB via BLAST e le allinea con
> strumenti come SAP: l'utente fornisce **solo le sequenze**, ma l'allineamento finale è, di
> fatto, guidato dalla struttura — un allineamento "strutturale" senza che tu debba avere le
> strutture in mano. [source](https://tcoffee.org/Projects/expresso/)

# Read aloud

KP.0.Definition: Cosa sono i metodi basati sulla struttura.
I metodi basati sulla struttura costruiscono l'allineamento multiplo sfruttando non solo la
sequenza, ma anche la forma tridimensionale delle proteine. Expresso è la versione
strutturale di T-Coffee.

KP.1.Concept: Perché la struttura è più affidabile.
Il motivo è quello che abbiamo già incontrato: la struttura si conserva molto più a lungo
della sequenza. Basta un trenta per cento di identità perché metà dei residui sia già
sovrapponibile nello spazio. Quindi, se conosci le strutture, allineare guardando alla forma
ti dà colonne più affidabili, soprattutto per proteine molto divergenti, dove i metodi basati
sulla sola sequenza si perdono.

KP.2.Procedure: Come lavora Expresso.
Nella pratica Expresso, per ogni sequenza, va a cercare nel Protein Data Bank delle strutture
omologhe già note. Poi usa gli allineamenti strutturali tra queste come vincoli dentro la
libreria di consistenza di T-Coffee. È, in sostanza, la consistenza di T-Coffee, ma con
vincoli che vengono dalla struttura invece che dalla sola sequenza.

KP.3.CoolFact: Struttura senza avere le strutture.
E qui la parte comoda: Expresso recupera le strutture in automatico dal PDB e le allinea da
solo. Tu gli dai soltanto le sequenze, ma l'allineamento che ottieni è di fatto guidato dalla
struttura. Ottieni un allineamento strutturale senza dover avere le strutture in mano.

# Question and Answer

Q. Cosa distingue i metodi basati sulla struttura dagli altri?
A. Usano l'informazione della **struttura 3D**, non solo la sequenza, per costruire l'MSA.

Q. Di quale programma Expresso è una modalità?
A. Di **T-Coffee**.

Q. Perché la struttura dà allineamenti più affidabili?
A. Perché si **conserva più a lungo** della sequenza (30% identità ≈ 50% residui
sovrapponibili), quindi rivela corrispondenze che la sequenza da sola nasconde.

Q. Da quale database Expresso recupera le strutture?
A. Dal **PDB** (Protein Data Bank).

Q. Come integra Expresso la struttura nella pipeline di T-Coffee?
A. Come **vincoli strutturali** dentro la **libreria di consistenza**.

Q. Quando conviene un metodo strutturale?
A. Quando le proteine sono **divergenti** ma hanno una **struttura 3D nota** da sfruttare.
