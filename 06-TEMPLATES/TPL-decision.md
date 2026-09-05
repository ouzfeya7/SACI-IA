---
id: "TPL-decision"
type: "template"
title: "Template — Note de Décision"
---

# ⚠️ TEMPLATE — Copier-coller, NE PAS modifier ce fichier

---

```yaml
---
id: "DEC-YYYY-MM-DD-[slug]"              # Ex: DEC-2026-09-15-choix-modele-ia
type: "decision"
title: "[Titre court de la décision]"
date: "YYYY-MM-DD"
decided_by: null                         # Qui a pris la décision
decision_status: "ACTIVE"               # ACTIVE | SUPERSEDED | CANCELLED
context_project: null                   # Ex: "PROJ-P03"
context_meeting: null                   # Ex: "MR-2026-09-15-kickoff"
created_date: "YYYY-MM-DD"
created_by: "humain"
tags: []
superseded_by: null                     # Si SUPERSEDED, lien vers la nouvelle décision
---
```

# DEC-YYYY-MM-DD — [Titre de la décision]

## 🎯 Décision

> **[Énoncer la décision en une phrase claire et non-ambiguë.]**

---

## Contexte

[Pourquoi cette décision était-elle nécessaire ? Quel problème résout-elle ?]

---

## Options considérées

| Option | Avantages | Inconvénients |
|---|---|---|
| **Option A — [Choisie]** ✅ | [Avantages] | [Inconvénients] |
| Option B | [Avantages] | [Inconvénients] |
| Option C | [Avantages] | [Inconvénients] |

---

## Rationale

[Pourquoi l'Option A a-t-elle été choisie ? Quels critères ont guidé la décision ?]

---

## Conséquences

### Positives
- [Conséquence positive 1]

### Risques / Coûts acceptés
- [Risque ou coût accepté]

---

## Actions déclenchées

| Action | Responsable | Ajoutée au board ? |
|---|---|---|
| [Action découlant de cette décision] | [Nom] | ☐ |
