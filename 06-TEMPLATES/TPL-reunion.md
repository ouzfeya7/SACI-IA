---
id: "TPL-reunion"
type: "template"
title: "Template — Compte-Rendu de Réunion"
---

# ⚠️ TEMPLATE — Copier-coller, NE PAS modifier ce fichier

---

```yaml
---
id: "MR-YYYY-MM-DD-[slug]"               # Ex: MR-2026-09-15-kickoff-anacim
type: "meeting"
title: "[Titre de la réunion]"
date: "YYYY-MM-DD"
time: "HH:MM"
duration_min: 60
location: null                           # Lieu ou "Visio" ou "Téléphone"
organizer: null
participants: []
# Format participant:
# - name: "Prénom Nom"
#   role: "Rôle dans la réunion"
#   organization: "Organisation"
related_project: null                    # Ex: "PROJ-P04"
related_partners: []                     # Ex: ["FICHE-ANACIM"]
created_date: "YYYY-MM-DD"
created_by: "humain"                     # humain | ia
tags: []
---
```

# MR-YYYY-MM-DD — [Titre de la réunion]

## 🎯 Ordre du jour

1. Point 1
2. Point 2
3. Point 3

---

## 📝 Notes de réunion

### Point 1 — [Titre]

[Notes]

### Point 2 — [Titre]

[Notes]

---

## ✅ Décisions prises

> ⚠️ Chaque décision doit générer une note DEC- dans `decisions/`

| Décision | Responsable | Référence |
|---|---|---|
| [Décision 1] | [Nom] | [[DEC-YYYY-MM-DD-slug]] |

---

## ⚡ Actions identifiées

> ⚠️ Chaque action doit être ajoutée dans `00-COCKPIT/ACTIONS.md`

| Action | Responsable | Deadline | Ajoutée au board ? |
|---|---|---|---|
| [Action 1] | [Nom] | YYYY-MM-DD | ☐ |
| [Action 2] | [Nom] | YYYY-MM-DD | ☐ |

---

## 🚫 Points de blocage identifiés

| Blocage | Impact | Débloqué par |
|---|---|---|
| [Blocage 1] | [Impact] | [Personne/Événement] |

---

## 📅 Prochaine réunion

- **Date** : À définir
- **Ordre du jour prévisionnel** :
