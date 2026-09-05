---
type: "system-schema"
title: "Schémas YAML — Référentiel des Types de Notes"
created_date: "2026-09-05"
version: "1.0"
---

# Schémas YAML — Référentiel des Types de Notes SACI-Brain

> Ce fichier définit les **schémas canoniques** de chaque type de note.
> Toute IA opérant dans ce vault doit valider les frontmatters contre ces schémas.

---

## Schéma : `project` (Note de Projet)

```yaml
# CHAMPS OBLIGATOIRES
id: string                  # Format: "PROJ-P[XX]" — unique dans le vault
type: "project"             # Valeur fixe
title: string               # Titre descriptif du projet
project_status: enum        # IDEATION | ACTIVE | ON-HOLD | COMPLETED | CANCELLED
priority: enum              # P0 | P1 | P2 | P3 | P4
created_date: date          # YYYY-MM-DD
deadline: date|null         # YYYY-MM-DD ou null
owner: string               # Humain | IA | Humain+IA
created_by: enum            # humain | ia
tags: array                 # Liste de strings

# CHAMPS OPTIONNELS (doivent être présents, valeur null si vide)
linked_area: string|null    # TECH-IA | PRODUIT-MOBILE | DONNEES-TERRAIN | FINANCE-LEGAL | COMMUNICATION | EQUIPE-RH
budget_fcfa: number|null
risks: array                # [{id, description, probability, mitigation}]
blockers: array             # [{id, description, blocking_since, unblocked_by, escalation_date}]
milestones: array           # [{id, title, target_date, status}]
related_projects: array     # ["PROJ-PXX"]
related_resources: array    # ["WIKI-xxx", "FICHE-xxx"]
```

---

## Schéma : `meeting` (Compte-Rendu de Réunion)

```yaml
# CHAMPS OBLIGATOIRES
id: string                  # Format: "MR-YYYY-MM-DD-[slug]"
type: "meeting"
title: string
date: date                  # YYYY-MM-DD
created_date: date
created_by: enum            # humain | ia
tags: array

# CHAMPS OPTIONNELS
time: string|null           # "HH:MM"
duration_min: number|null
location: string|null
organizer: string|null
participants: array         # [{name, role, organization}]
related_project: string|null  # "PROJ-PXX"
related_partners: array     # ["FICHE-xxx"]
```

---

## Schéma : `decision` (Note de Décision)

```yaml
# CHAMPS OBLIGATOIRES
id: string                  # Format: "DEC-YYYY-MM-DD-[slug]"
type: "decision"
title: string
date: date                  # YYYY-MM-DD
decision_status: enum       # ACTIVE | SUPERSEDED | CANCELLED
created_date: date
created_by: enum

# CHAMPS OPTIONNELS
decided_by: string|null
context_project: string|null  # "PROJ-PXX"
context_meeting: string|null  # "MR-YYYY-MM-DD-slug"
superseded_by: string|null   # "DEC-YYYY-MM-DD-slug" si SUPERSEDED
tags: array
```

---

## Schéma : `raw-note` (Note Brute Inbox)

```yaml
# CHAMPS OBLIGATOIRES
id: string                  # Format: "RAW-YYYY-MM-DD-[slug]"
type: "raw-note"
inbox_status: enum          # RAW | PROCESSING | PROMOTED | DISCARDED
captured_date: date
captured_by: enum           # humain | ia

# CHAMPS OPTIONNELS
source: string|null         # Réunion | Lecture | Idée | Email | Conversation
tags: array
promoted_to: string|null    # Lien vers la note créée si PROMOTED
```

---

## Schéma : `wiki` (Page Wiki)

```yaml
# CHAMPS OBLIGATOIRES
id: string                  # Format: "WIKI-[slug]"
type: "wiki"
title: string
created_date: date
last_updated: date
created_by: enum
tags: array

# CHAMPS OPTIONNELS
sources: array              # Liste des sources
related_notes: array        # Liens vers d'autres notes
status: enum                # DRAFT | VALIDATED | DEPRECATED
```

---

## Schéma : `partner-sheet` (Fiche Partenaire)

```yaml
# CHAMPS OBLIGATOIRES
id: string                  # Format: "FICHE-[Nom]"
type: "partner-sheet"
title: string
full_name: string|null
acronym: string|null
country: string
category: enum              # institutionnel | technique-scientifique | terrain-communautaire | economique-prive | bailleur-international
relationship_status: enum   # IDENTIFIE | PREMIER-CONTACT-A-INITIER | EN-DISCUSSION | ACCORD-VERBAL | ACCORD-SIGNE | INACTIF
created_date: date
last_updated: date
created_by: enum
tags: array
priority: enum              # P0 | P1 | P2 | P3

# CHAMPS OPTIONNELS
contact_person: string|null
contact_email: string|null
contact_phone: string|null
contact_linkedin: string|null
related_projects: array
related_actions: array
```

---

## Règles de validation cross-schéma

1. Tout `id` doit être **unique** dans l'ensemble du vault
2. Tout lien `related_projects: ["PROJ-PXX"]` doit pointer vers un fichier existant
3. Tout lien `related_actions: ["A-XXX"]` doit exister dans `00-COCKPIT/ACTIONS.md`
4. Les dates `created_date` ne peuvent pas être dans le futur
5. `deadline` ne peut pas être antérieure à `created_date`
6. Un projet `COMPLETED` ou `CANCELLED` doit être dans `04-ARCHIVES/`
