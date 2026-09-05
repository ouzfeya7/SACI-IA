---
type: "vault-index"
title: "README — SACI-Brain : Second Cerveau SACI·AI"
version: "1.0"
created_date: "2026-09-05"
---

# 🧠 SACI-Brain — Second Cerveau SACI·AI
## *Système de Gestion de la Connaissance · Hybride PARA + Zettelkasten + LLM-Wiki*

---

## 🗺️ Arborescence Complète

```
SACI-Brain/
│
├── AGENTS.md                          ← 🔴 LIRE EN PREMIER — Contrat de fonctionnement IA
├── README.md                          ← Ce fichier — Index du vault
│
├── 00-COCKPIT/                        ← 🎛️ Tableau de bord opérationnel
│   ├── COCKPIT.md                     │   Vue d'ensemble, statuts projets, KPIs
│   └── ACTIONS.md                     │   Board des prochaines actions (NEXT/WAITING/SOMEDAY)
│
│   Owner: Humain (lecture quotidienne)
│   IA: Lecture obligatoire · Peut proposer des mises à jour
│
├── 01-PROJECTS/                       ← 📁 Projets actifs (méthode PARA)
│   ├── P01-POC-Dakar/
│   │   ├── PROJ-P01-POC-Dakar.md     │   Fiche projet principale (frontmatter = source de vérité)
│   │   ├── meetings/                 │   Comptes-rendus MR-YYYY-MM-DD-*.md
│   │   ├── decisions/               │   Décisions DEC-YYYY-MM-DD-*.md
│   │   └── deliverables/            │   Livrables du projet
│   ├── P02-Financement-POC/
│   │   ├── PROJ-P02-Financement-POC.md
│   │   ├── meetings/
│   │   └── decisions/
│   ├── P03-Architecture-IA/
│   │   ├── PROJ-P03-Architecture-IA.md
│   │   └── meetings/
│   └── P04-Partenariats/
│       ├── PROJ-P04-Partenariats.md
│       └── meetings/
│
│   Owner: Humain (décisions) · IA (rédaction, synthèse, linting)
│
├── 02-AREAS/                          ← 🌐 Domaines de responsabilité continue
│   ├── TECH-IA/                      │   IA, modèles, pipeline, DevOps
│   ├── PRODUIT-MOBILE/               │   Flutter, UX, fonctionnalités app
│   ├── DONNEES-TERRAIN/              │   Collecte données, relais communautaires
│   ├── FINANCE-LEGAL/                │   Budget, statut juridique, contrats
│   ├── COMMUNICATION/                │   Branding, réseaux, relations presse
│   └── EQUIPE-RH/                    │   Recrutement, rôles, partenariats humains
│
│   Owner: Humain · IA: Lecture et proposition de mises à jour
│
├── 03-RESOURCES/                      ← 📚 Base de connaissance (permanente)
│   ├── wiki/                         │   Pages wiki WIKI-*.md (connaissance compilée)
│   │   ├── WIKI-saci-ai-vision.md
│   │   ├── WIKI-contexte-inondations-dakar.md
│   │   ├── WIKI-modele-prediction-inondation.md
│   │   ├── WIKI-modele-economique.md
│   │   └── WIKI-analyse-concurrence.md
│   ├── market-intelligence/          │   Études de marché MKT-*.md
│   ├── references-scientifiques/     │   Articles, rapports (GFDRR, BM, ANACIM…)
│   └── partenaires-fiches/           │   Fiches FICHE-*.md
│       ├── FICHE-ANACIM.md
│       ├── FICHE-PROGEP.md
│       ├── FICHE-GOKHBI.md
│       └── FICHE-CSE.md
│
│   Owner: IA (création, mise à jour) · Humain (validation)
│
├── 04-ARCHIVES/                       ← 🗄️ Notes inactives (NE PAS modifier)
│   ├── completed/                    │   Projets COMPLETED
│   └── deprecated/                   │   Notes CANCELLED ou DISCARDED
│
│   Owner: IA (déplacement sur instruction) · Humain (validation de l'archivage)
│
├── 05-INBOX/                          ← 📥 Zone de capture brute (non traitée)
│                                      │   RAW-YYYY-MM-DD-*.md
│
│   Owner: Humain (capture) · IA (traitement selon AGENTS.md §6)
│
├── 06-TEMPLATES/                      ← 📋 Modèles de notes (NE PAS modifier)
│   ├── TPL-projet.md
│   ├── TPL-reunion.md
│   ├── TPL-decision.md
│   ├── TPL-note-brute.md
│   ├── TPL-wiki.md
│   └── TPL-fiche-partenaire.md
│
│   Owner: Humain · IA: Lecture seule (sauf pour créer des notes à partir des templates)
│
└── 07-SYSTEM/                         ← ⚙️ Configuration et logs IA
    ├── schemas/
    │   └── SCHEMAS.md                │   Schémas YAML de validation
    └── logs/
        └── LOG-INBOX-YYYY-MM-DD.md  │   Logs des actions IA
│
│   Owner: IA (écriture) · Humain (lecture)
```

---

## 🔑 Principes fondamentaux

| Principe | Règle |
|---|---|
| **Source Unique de Vérité** | Un fait = un seul endroit. Jamais de duplication. |
| **Frontmatter = État du monde** | Les statuts vivent dans le YAML. Jamais en texte libre. |
| **Anti-Fantôme** | Pas de tâche créée sans action concrète et propriétaire. |
| **Loi IA** | L'IA lit `AGENTS.md` avant toute action. |
| **TODO explicite** | Information manquante → `<!-- TODO: DONNÉE MANQUANTE -->` |

---

## 🚀 Démarrage rapide

1. **Lire** → `AGENTS.md` (si vous êtes une IA)
2. **Piloter** → `00-COCKPIT/COCKPIT.md`
3. **Agir** → `00-COCKPIT/ACTIONS.md`
4. **Capturer** → Créer une note dans `05-INBOX/` depuis `06-TEMPLATES/TPL-note-brute.md`
5. **Connaître** → Naviguer dans `03-RESOURCES/wiki/`

---

*Vault initialisé le 2026-09-05 · Source : SACI.docx (document fondateur) · IA : Antigravity*
