---
id: "PROJ-P03"
type: "project"
title: "Architecture IA — Modèle de prédiction et pipeline de données"
project_status: "ACTIVE"
priority: "P1"
created_date: "2026-09-05"
deadline: "2027-01-31"
owner: "Humain+IA"
created_by: "ia"
tags: ["ia", "xgboost", "lightgbm", "flutter", "pipeline-données", "architecture"]
linked_area: "TECH-IA"
blockers: []
stack_technique:
  frontend: "Flutter (iOS + Android)"
  modele_ia: ["XGBoost", "LightGBM"]
  approche: "Courbes de dommage (damage functions)"
  données_entrée: ["ANACIM météo", "OpenStreetMap Sénégal", "Retours terrain utilisateurs"]
  diffusion: ["Application mobile", "SMS (offline/non connectés)"]
  retraining: "Mensuel (boucle retour terrain)"
milestones:
  - id: "M-P03-001"
    title: "Documentation architecture IA complète"
    target_date: "2026-10-31"
    status: "NEXT"
  - id: "M-P03-002"
    title: "Prototype modèle prédictif (données synthétiques)"
    target_date: "2026-12-31"
    status: "IDEATION"
  - id: "M-P03-003"
    title: "Intégration données ANACIM en temps réel"
    target_date: "2027-01-31"
    status: "IDEATION"
related_projects: ["PROJ-P01", "PROJ-P04"]
related_resources: ["WIKI-modele-prediction-inondation", "WIKI-stack-technique-saci"]
---

# PROJ-P03 — Architecture IA SACI·AI

## Vision technique

SACI·AI croise **trois flux de données** pour générer une alerte personnalisée par maison :

```
Données météo (ANACIM)  →
Cartographie fine (OSM)  →  Modèle IA  →  Alerte personnalisée + Estimation pertes
Retours terrain (users)  →
```

## Composantes du système

### 1. Modèle de prédiction (Core IA)

**Algorithmes** : XGBoost / LightGBM
**Approche** : Courbes de dommage (damage functions) calibrées sur données sénégalaises
**Horizon de prédiction** : ≥ 24 heures avant événement pluvieux critique
**Granularité** : Échelle du bâtiment / de la rue

**Features d'entrée** :
- Intensité et localisation des précipitations prévues (ANACIM)
- Altitude et topographie fine (OSM + données terrain)
- Type de bâtiment / vulnérabilité structurelle
- Historique des inondations passées (PROGEP)
- Retours terrain validés (boucle d'amélioration continue)

**Sorties** :
- Score de risque d'inondation (0-100%)
- Estimation des pertes matérielles (fourchette FCFA)
- Conseils d'action personnalisés
- Carte de risque communautaire

### 2. Application mobile (Frontend)

**Framework** : Flutter (cross-platform iOS + Android)
**Mode offline** : ✅ Obligatoire (zones non connectées)
**Diffusion SMS** : ✅ Pour populations sans smartphone
**Langues** : Français + Wolof (minimum)

**Interfaces principales** :
1. Démarrage / Authentification
2. Accueil (alertes en cours)
3. Détails des alertes
4. Carte de mon quartier
5. Signalement post-inondation (préjudices immatériels)
6. Profil et réglages
7. Aide et mode d'emploi

### 3. Pipeline de données

```
Source → Collecte → Nettoyage → Modèle → Alertes → App/SMS
                                    ↑
                           Retours terrain (mensuel)
```

### 4. Boucle d'amélioration continue

- Questionnaire post-inondation : pertes réelles, préjudices immatériels (santé, éducation, déplacement)
- Réentraînement mensuel du modèle avec les nouvelles données
- Partage des données anonymisées avec ANACIM, PROGEP, décideurs

## Préjudices immatériels (différenciateur clé)

> *"Pour la première fois, des données sur la santé mentale, l'éducation et l'accès aux soins post-inondation seront collectées."*

Champs collectés post-sinistre :
- Enfants privés d'école (jours)
- Accès aux soins compromis
- Personnes âgées isolées
- Stress / déplacement forcé
- Pertes de revenus commerciaux

## Partenaires données

| Partenaire | Données fournies |
|---|---|
| ANACIM | Prévisions météo, historique pluies |
| PROGEP | Cartographie zones inondables, historique sinistres |
| OpenStreetMap Sénégal | Cartographie bâtiments, rues |
| NOAA | Données météo satellitaires complémentaires |
| Utilisateurs | Retours terrain, signalements, validation alertes |

---
*Projet créé le 2026-09-05*
