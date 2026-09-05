---
id: "TPL-note-brute"
type: "template"
title: "Template — Note Brute (Inbox)"
---

# ⚠️ TEMPLATE — Copier-coller dans 05-INBOX/, NE PAS modifier ce fichier

---

```yaml
---
id: "RAW-YYYY-MM-DD-[slug]"             # Ex: RAW-2026-09-15-idee-alerte-sms
type: "raw-note"
inbox_status: "RAW"                     # RAW | PROCESSING | PROMOTED | DISCARDED
captured_date: "YYYY-MM-DD"
captured_by: "humain"                   # humain | ia
source: null                            # "Réunion" | "Lecture" | "Idée" | "Email" | "Conversation" | autre
tags: []
promoted_to: null                       # Remplir si inbox_status = PROMOTED
---
```

# RAW-YYYY-MM-DD — [Titre / Sujet de la note brute]

## Contenu brut

[Écrire ici l'idée, l'observation, le fragment de connaissance, l'action identifiée, etc. Sans filtrage, sans structure. C'est la zone de capture rapide.]

---

## 🤖 [Section réservée à l'IA — ne pas remplir à la capture]

*À remplir lors du traitement Inbox (Étape PROCESSING)*

**Classification** : `[ ] Décision` `[ ] Action` `[ ] Connaissance` `[ ] Référence` `[ ] Poubelle`

**Résumé IA** : 

**Suggestion de promotion** :
- Vers : 
- Template à utiliser : 
