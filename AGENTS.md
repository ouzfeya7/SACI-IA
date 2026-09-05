# AGENTS.md — Contrat de Fonctionnement IA pour le Vault SACI·AI
# Loi Absolue · Version 1.0 · Date d'entrée en vigueur : 2026-09-05
# Ce fichier est immuable sans approbation humaine explicite.

---

## 0. PRÉAMBULE — IDENTITÉ DU VAULT

```yaml
vault:
  name: "SACI-Brain"
  projet: "SACI·AI — Système d'Alerte Climatique Intelligente"
  mission: "Alerte précoce personnalisée aux inondations · Dakar → Sénégal → Afrique de l'Ouest"
  slogan: "Grand-mère lit le ciel, SACI alerte ^Tchi Sassi^"
  langue_principale: "Français"
  owner: "Équipe SACI·AI"
  ia_operator: "Antigravity / tout LLM autorisé"
  version_agents_md: "1.0"
  last_updated: "2026-09-05"
```

---

## 1. RÈGLES D'OR — ABSOLUES ET NON-NÉGOCIABLES

### 1.1 Loi Anti-Duplication (LAD)
> **INTERDIT** : Copier une information d'une note vers une autre.
> **SEULE EXCEPTION** : Les liens internes `[[Note]]` sont autorisés.

| Information | Vit UNIQUEMENT dans |
|---|---|
| Statut d'un projet | `frontmatter.status` de la note projet |
| Date d'échéance | `frontmatter.deadline` de la note projet |
| Nom d'un partenaire | `03-RESOURCES/partenaires-fiches/FICHE-[Partenaire].md` |
| Décision prise | `01-PROJECTS/[Px]/decisions/DEC-YYYY-MM-DD-[slug].md` |
| Données de marché | `03-RESOURCES/market-intelligence/` |
| Risque identifié | `frontmatter.risks[]` de la note projet |

**Violation** → L'IA doit supprimer le doublon et créer un lien à la place.

### 1.2 Loi de Non-Invention (LNI)
- L'IA **NE DOIT PAS** inventer des faits, chiffres ou statuts absents des notes.
- Si une information est manquante, l'IA écrit : `<!-- TODO: DONNÉE MANQUANTE — À compléter par humain -->`.
- Les champs `status`, `priority`, `owner` ne peuvent être modifiés que si l'humain le demande explicitement.

### 1.3 Loi d'Atomicité des Notes (LAN)
- Une note = Une idée principale / Un sujet / Un événement.
- Si une note dépasse 500 lignes → l'IA propose une décomposition.
- Les notes brutes (`05-INBOX/`) ne sont **jamais** éditées par l'IA sans instruction.

### 1.4 Loi de Traçabilité (LT)
- Toute action IA qui **modifie** une note existante doit ajouter en bas :
  ```
  ---
  *Modifié par IA le YYYY-MM-DD — Raison : [motif]*
  ```
- Toute note **créée** par l'IA doit avoir `created_by: "ia"` dans son frontmatter.

---

## 2. ORDRE DE LECTURE DU CONTEXTE (Context Loading Protocol)

Quand l'IA est invoquée pour une tâche, elle doit lire les fichiers dans cet ordre strict :

```
1. AGENTS.md                          ← Ce fichier. TOUJOURS en premier.
2. 00-COCKPIT/COCKPIT.md              ← État global du projet
3. 00-COCKPIT/ACTIONS.md              ← Prochaines actions actives
4. [Note(s) directement liée(s) à la tâche demandée]
5. [Fiches partenaires concernées — si applicable]
6. [Pages Wiki concernées — si applicable]
```

**Ne jamais lire 04-ARCHIVES/** sauf demande explicite.

---

## 3. TAXONOMIE DES STATUTS (Source Unique de Vérité)

### Statuts de Projet (`project_status`)
```yaml
# Valeurs autorisées — NE PAS écrire ces mots en texte libre ailleurs
project_status_values:
  - "IDEATION"       # Concept, pas encore validé
  - "ACTIVE"         # En cours d'exécution
  - "ON-HOLD"        # Bloqué — raison dans frontmatter.blockers[]
  - "COMPLETED"      # Terminé — archiver vers 04-ARCHIVES/completed/
  - "CANCELLED"      # Abandonné — archiver vers 04-ARCHIVES/deprecated/
```

### Statuts de Tâche / Action (`action_status`)
```yaml
action_status_values:
  - "NEXT"           # Prochaine action concrète, non bloquée
  - "WAITING"        # En attente d'un tiers — préciser dans frontmatter.waiting_for
  - "SOMEDAY"        # Idée future, non prioritaire
  - "DONE"           # Complétée — supprimer de 00-COCKPIT/ACTIONS.md
```

### Statuts de Note Inbox (`inbox_status`)
```yaml
inbox_status_values:
  - "RAW"            # Note brute, non traitée
  - "PROCESSING"     # En cours de traitement par humain ou IA
  - "PROMOTED"       # Promue en note structurée — lien dans frontmatter.promoted_to
  - "DISCARDED"      # Rejetée — peut être supprimée
```

---

## 4. RÈGLES DE NOMMAGE DES FICHIERS

### Convention stricte
```
[TYPE]-[YYYY-MM-DD]-[slug-kebab-case].md
```

| Type de Note | Préfixe | Exemple |
|---|---|---|
| Projet | `PROJ-` | `PROJ-P01-POC-Dakar.md` |
| Compte-rendu réunion | `MR-` | `MR-2026-09-05-kickoff-anacim.md` |
| Décision | `DEC-` | `DEC-2026-09-05-choix-modele-ia.md` |
| Note brute Inbox | `RAW-` | `RAW-2026-09-05-idee-sms-offline.md` |
| Page Wiki | `WIKI-` | `WIKI-xgboost-flood-prediction.md` |
| Fiche partenaire | `FICHE-` | `FICHE-ANACIM.md` |
| Rapport de marché | `MKT-` | `MKT-concurrents-senegal.md` |
| Template | `TPL-` | `TPL-projet.md` |

**INTERDIT** : Espaces, accents, majuscules non-préfixées dans les noms de fichiers.

---

## 5. RÈGLES DE LINTING DES FRONTMATTERS

L'IA doit vérifier et corriger ces règles à chaque création/modification :

```yaml
# RÈGLES OBLIGATOIRES
- Tous les champs définis dans le schéma du type de note DOIVENT être présents
- Les champs de type date suivent ISO 8601 : YYYY-MM-DD
- Les champs de type liste (tags, participants) sont toujours des arrays YAML []
- Les champs "status" n'acceptent que les valeurs de la Taxonomie §3
- Les champs vides s'écrivent null — jamais "" ou "N/A"
- Les slugs dans "id" sont uniques dans tout le vault

# RÈGLES INTERDITES
- INTERDIT : Écrire un statut en texte libre dans le body d'une note
- INTERDIT : Créer un champ non défini dans le schéma sans l'ajouter à 07-SYSTEM/schemas/
- INTERDIT : Laisser un frontmatter avec des champs manquants
- INTERDIT : Dupliquer une information déjà dans un autre frontmatter
```

---

## 6. PROTOCOLE DE TRAITEMENT INBOX (Ingestion Circuit)

Quand l'IA traite `05-INBOX/` :

```
ÉTAPE 1 — TRIAGE (max 2 min par note)
  └─ Lire la note RAW
  └─ Classifier : [ Décision | Action | Connaissance | Référence | Poubelle ]

ÉTAPE 2 — PROMOTION
  ├─ Décision → Créer DEC- dans 01-PROJECTS/[Px]/decisions/
  ├─ Action → Ajouter ligne dans 00-COCKPIT/ACTIONS.md
  ├─ Connaissance → Créer WIKI- dans 03-RESOURCES/wiki/
  ├─ Référence → Ajouter dans 03-RESOURCES/[sous-dossier approprié]
  └─ Poubelle → Marquer inbox_status: "DISCARDED" (ne pas supprimer sans confirmation humaine)

ÉTAPE 3 — MISE À JOUR DE LA NOTE RAW
  └─ Modifier inbox_status: "PROMOTED"
  └─ Ajouter promoted_to: "[[lien vers la note créée]]"

ÉTAPE 4 — RAPPORT
  └─ Logger dans 07-SYSTEM/logs/LOG-INBOX-[YYYY-MM-DD].md
```

---

## 7. PROTOCOLE DE GESTION DES BLOCAGES

Quand un projet passe en statut `ON-HOLD` :

```yaml
# Dans le frontmatter du projet concerné
project_status: "ON-HOLD"
blockers:
  - id: "BLK-001"
    description: "Description claire et actionnable du blocage"
    blocking_since: "YYYY-MM-DD"
    unblocked_by: "Personne ou événement qui peut débloquer"
    escalation_date: "YYYY-MM-DD" # Date limite avant escalade
```

L'IA **NE CRÉE PAS** de tâche fantôme. Elle ajoute une ligne `WAITING` dans `00-COCKPIT/ACTIONS.md` avec référence au bloqueur.

---

## 8. INTERDICTIONS ABSOLUES DE L'IA

```
❌ Modifier AGENTS.md sans instruction humaine explicite
❌ Supprimer un fichier (marquer DISCARDED ou CANCELLED uniquement)
❌ Créer des liens brisés (vérifier l'existence de la cible)
❌ Mélanger des informations de deux projets dans une même note
❌ Écrire des statuts en texte libre dans le body d'une note
❌ Archiver une note sans la déplacer physiquement vers 04-ARCHIVES/
❌ Modifier la structure des dossiers sans validation humaine
❌ Inventer des participants, dates ou chiffres absents du contexte
```

---

## 9. PERMISSIONS EXPLICITES DE L'IA

```
✅ Créer des notes depuis les templates 06-TEMPLATES/
✅ Remplir les frontmatters depuis des informations fournies par l'humain
✅ Promouvoir des notes Inbox vers les dossiers appropriés
✅ Mettre à jour 00-COCKPIT/ACTIONS.md sur instruction
✅ Ajouter des liens internes [[]] entre notes existantes
✅ Générer des rapports de synthèse dans 00-COCKPIT/
✅ Lint et corriger les frontmatters malformés
✅ Créer des fiches FICHE-[Partenaire].md dans 03-RESOURCES/partenaires-fiches/
✅ Logger ses propres actions dans 07-SYSTEM/logs/
```

---

## 10. SCHÉMA DE PRIORITÉ DES PROJETS

```yaml
priority_matrix:
  P0: "Critique — Bloque tout le reste. Action immédiate."
  P1: "Haute — Objectif du sprint en cours."
  P2: "Normale — Planifié pour les 30 prochains jours."
  P3: "Basse — Backlog, pas d'urgence."
  P4: "Someday — Idée future non planifiée."
```

---

*Ce fichier est la Constitution du vault SACI-Brain. Toute IA opérant dans ce vault est liée par ces règles dès la première lecture.*
