---
id: "TPL-projet"
type: "template"
title: "Template — Note de Projet"
---

# ⚠️ TEMPLATE — Copier-coller, NE PAS modifier ce fichier

---

```yaml
---
id: "PROJ-[PXX]"                         # Ex: PROJ-P05
type: "project"
title: "[Titre du projet]"
project_status: "IDEATION"               # IDEATION | ACTIVE | ON-HOLD | COMPLETED | CANCELLED
priority: "P2"                           # P0 | P1 | P2 | P3 | P4
created_date: "YYYY-MM-DD"
deadline: "YYYY-MM-DD"
owner: "Humain"                          # Humain | IA | Humain+IA
created_by: "humain"                     # humain | ia
tags: []
linked_area: null                        # TECH-IA | PRODUIT-MOBILE | DONNEES-TERRAIN | FINANCE-LEGAL | COMMUNICATION | EQUIPE-RH
budget_fcfa: null
risks: []
# Format risque:
# - id: "R-XXX"
#   description: "Description actionnable"
#   probability: "HAUTE | MOYENNE | FAIBLE"
#   mitigation: "Mesure palliative"
blockers: []
# Format bloqueur:
# - id: "BLK-XXX"
#   description: "Description du blocage"
#   blocking_since: "YYYY-MM-DD"
#   unblocked_by: "Personne ou événement"
#   escalation_date: "YYYY-MM-DD"
milestones: []
# Format milestone:
# - id: "M-XXX-001"
#   title: "Titre du jalon"
#   target_date: "YYYY-MM-DD"
#   status: "NEXT | DONE | ON-HOLD"
related_projects: []
related_resources: []
---
```

# PROJ-[PXX] — [Titre du projet]

## Objectif

[Décrire en 2-3 phrases ce que ce projet doit accomplir et pourquoi c'est important pour SACI·AI.]

## Contexte

[Pourquoi ce projet existe-t-il maintenant ? Quelle opportunité ou contrainte l'a déclenché ?]

## Périmètre

- **Inclus** :
- **Exclu** :
- **Durée** :
- **Indicateurs de succès** :

## Livrables attendus

- [ ] Livrable 1
- [ ] Livrable 2

## Réunions & Décisions

→ Voir `meetings/` et `decisions/` dans ce dossier.

## Journal de bord

| Date | Événement | Notes |
|---|---|---|
| YYYY-MM-DD | Création du projet | - |
