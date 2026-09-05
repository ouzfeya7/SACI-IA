---
id: "PROJ-P01"
type: "project"
title: "POC Dakar — Déploiement Pilote SACI·AI"
project_status: "ACTIVE"
priority: "P0"
created_date: "2026-09-05"
deadline: "2027-03-31"
owner: "Humain"
created_by: "ia"
tags: ["poc", "dakar", "terrain", "pikine", "guediawaye"]
linked_area: "DONNEES-TERRAIN"
budget_fcfa: null
budget_notes: "À définir — voir tableau budget SACI.docx"
risks:
  - id: "R-001"
    description: "Faible taux d'adoption initial par les habitants"
    probability: "MOYENNE"
    mitigation: "Relais communautaires + mode SMS offline"
  - id: "R-002"
    description: "Accès difficile aux données terrain fines (bathymétrie, topographie)"
    probability: "HAUTE"
    mitigation: "Partenariat PROGEP + OpenStreetMap Sénégal"
blockers: []
milestones:
  - id: "M-001"
    title: "Choix des 2-3 quartiers pilotes"
    target_date: "2026-09-30"
    status: "NEXT"
  - id: "M-002"
    title: "Déploiement beta avec 100 utilisateurs test"
    target_date: "2027-01-31"
    status: "IDEATION"
  - id: "M-003"
    title: "Premier cycle d'alerte en conditions réelles"
    target_date: "2027-03-31"
    status: "IDEATION"
related_projects: ["PROJ-P03", "PROJ-P04"]
related_resources: ["WIKI-contexte-inondations-dakar", "FICHE-ANACIM", "FICHE-PROGEP", "FICHE-GOKHBI"]
---

# PROJ-P01 — POC Dakar : Déploiement Pilote SACI·AI

## Objectif

Déployer SACI·AI dans **2 à 3 quartiers pilotes** de la région dakaroise (Pikine, Guédiawaye ou Grand-Yoff) pour valider :
1. La pertinence des alertes personnalisées à l'échelle de la maison/rue
2. L'efficacité du modèle de prédiction des pertes matérielles
3. L'adoption par les populations ciblées
4. Le fonctionnement du maillage de relais communautaires

## Contexte

> *400 000 personnes exposées aux inondations dans la région dakaroise (PROGEP/Banque Mondiale).*
> *Pikine, Guédiawaye, Grand-Yoff et Rufisque sont les zones les plus vulnérables.*

Les quartiers informels concentrent les populations les plus exposées. SACI·AI leur donnera un outil pour anticiper et agir.

## Périmètre du POC

- **Zones géographiques** : 2-3 quartiers à identifier parmi Pikine / Guédiawaye / Grand-Yoff
- **Cibles** : Ménages, petits commerçants, écoles, centres de santé
- **Durée** : Septembre 2026 → Mars 2027 (saison des pluies incluse)
- **Indicateurs de succès** :
  - 100+ utilisateurs en beta test
  - 1 cycle d'alerte en conditions réelles
  - 10 relais communautaires formés
  - Taux de délivrance SMS ≥ 80%

## Technologies impliquées

- **Frontend** : Flutter (iOS + Android)
- **IA** : XGBoost / LightGBM (courbes de dommage)
- **Données** : ANACIM (météo), OpenStreetMap Sénégal (cartographie), retours terrain
- **Diffusion** : SMS pour zones non connectées + application mobile

## Livrables attendus

- [ ] Rapport de sélection des quartiers pilotes
- [ ] Protocole de collecte de données terrain
- [ ] Application beta déployée
- [ ] Rapport de retour terrain post-saison des pluies
- [ ] Analyse d'impact : pertes évitées, alertes délivrées

## Réunions & Décisions

→ Voir `meetings/` et `decisions/` dans ce dossier.

## Journal de bord

| Date | Événement | Notes |
|---|---|---|
| 2026-09-05 | Initialisation du projet dans le Second Brain | Basé sur SACI.docx |

---
*Projet créé le 2026-09-05 · Propriétaire : Humain · IA autorisée à lire et proposer des mises à jour*
