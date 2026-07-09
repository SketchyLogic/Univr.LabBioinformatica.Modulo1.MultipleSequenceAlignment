---
tags:
  - TYPE__/Concept/Model
  - PATH__/Math/Probability/HMM
  - MODULE__/MultipleSequenceAlignment
  - COMPLEXITY_LAYERS
  - EXAM_PREP
foundational: 4
prereqs: 1
density: 1
value: 4
CreatedAt: 2026-07-09
LastUpdateAt: 2026-07-09
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# Profile-HMM — livello 1: l'essenziale

> [!Info] Set a livelli · Prossimo: [[profile-hmm.level2]]

Un **HMM** (*Hidden Markov Model*, modello di Markov nascosto) è un modello
**probabilistico**: un sistema che passa da uno **stato** all'altro con certe probabilità e,
in ogni stato, **emette** un simbolo (qui: un amminoacido).

Un **profile-HMM** è un HMM che descrive un'**intera famiglia** di sequenze: cattura, per
ogni posizione, quali residui sono probabili e dove tendono a esserci inserzioni o delezioni.
È **più espressivo** di una matrice fissa (PAM/BLOSUM), perché la conservazione è descritta
**posizione per posizione**.

Due usi da ricordare:
- **In [[msa-uses-and-advantages|Pfam]]**: ogni famiglia proteica è un profile-HMM; serve a
  **cercare e classificare** nuove sequenze.
- **In [[probcons|ProbCons]]**: un **pair-HMM** guida l'allineamento a coppie.

> [!Hint] Idea chiave.
> HMM = "stati nascosti che emettono simboli con probabilità". Profile-HMM = un HMM che è il
> **ritratto probabilistico di una famiglia** di sequenze.

# TLDR

Un HMM è un modello a stati nascosti che emettono simboli con date probabilità; un
profile-HMM modella un'intera famiglia di sequenze posizione per posizione (più espressivo di
PAM/BLOSUM). Usato in Pfam (rappresentare/cercare famiglie) e in ProbCons (pair-HMM per
allineare).

# Recitation Anchors

- **HMM** = stati **nascosti** + probabilità di **transizione** e di **emissione**
- **Profile-HMM** = ritratto probabilistico di una **famiglia**, posizione per posizione
- Più espressivo di una **matrice fissa** (PAM/BLOSUM)
- **Pfam** (cerca/classifica famiglie) · **ProbCons** (pair-HMM per allineare)
