---
id: "WIKI-modele-prediction-inondation"
type: "wiki"
title: "Architecture IA — Modèle de prédiction des inondations SACI·AI"
created_date: "2026-09-05"
last_updated: "2026-09-05"
created_by: "ia"
tags: ["ia", "xgboost", "lightgbm", "machine-learning", "damage-functions", "prediction", "pipeline"]
sources: ["SACI.docx", "Architecture technique préliminaire"]
related_notes: ["PROJ-P03-Architecture-IA", "WIKI-stack-technique-saci", "FICHE-ANACIM"]
---

# WIKI — Modèle de Prédiction des Inondations SACI·AI

## Principe fondamental

> *"Croiser les données météorologiques, la cartographie fine des bâtiments et les retours terrain des habitants pour adresser une alerte personnalisée par maison."*

Le modèle produit, **≥ 24h avant un événement pluvieux critique** :
1. Un **score de risque** (0-100%) par bâtiment / unité de rue
2. Une **estimation des pertes matérielles** (fourchette en FCFA)
3. Des **conseils d'action personnalisés** (évacuer stock, protéger équipements…)

---

## Architecture du pipeline

```
┌─────────────────────────────────────────────────────┐
│                  SOURCES DE DONNÉES                 │
├──────────────┬──────────────┬──────────────────────┤
│   ANACIM     │     OSM      │   Retours terrain     │
│  (Météo)     │ (Carto fine) │   (Utilisateurs)      │
└──────┬───────┴──────┬───────┴──────────┬────────────┘
       │              │                  │
       ▼              ▼                  ▼
┌─────────────────────────────────────────────────────┐
│           COUCHE DE PRÉTRAITEMENT                   │
│  Nettoyage · Normalisation · Feature Engineering   │
└─────────────────────────┬───────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────┐
│              MODÈLE IA PRINCIPAL                    │
│         XGBoost / LightGBM + Damage Functions      │
│                                                     │
│  Input  → [météo + topo + bâti + historique]       │
│  Output → [score risque + estimation pertes]       │
└─────────────────────────┬───────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────┐
│              COUCHE DE DIFFUSION                    │
│  App Mobile (Flutter) · SMS · Relais communautaires│
└─────────────────────────┬───────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────┐
│         BOUCLE DE RETOUR & RÉENTRAÎNEMENT           │
│  Questionnaire post-sinistre → Validation →         │
│  Réentraînement mensuel du modèle                  │
└─────────────────────────────────────────────────────┘
```

---

## Features du modèle (variables d'entrée)

### Données météorologiques (ANACIM + NOAA)
- Intensité des précipitations prévues (mm/h)
- Localisation spatiale des précipitations
- Durée prévue de l'épisode pluvieux
- Historique des précipitations (30 derniers jours)
- Vitesse et direction du vent

### Données géospatiales (OpenStreetMap + PROGEP)
- Altitude et pente du terrain (MNT)
- Distance au réseau de drainage
- Type de sol et perméabilité
- Couverture imperméable (taux d'urbanisation)
- Présence d'infrastructures de rétention

### Données bâtimentaires
- Type de bâtiment (parpaing, bois, béton…)
- Surface au sol
- Hauteur du rez-de-chaussée
- Présence d'étage (refuge possible)
- Historique d'inondation du bâtiment

### Données socio-économiques
- Occupation (résidentiel, commercial, école, santé…)
- Valeur estimée du contenu à risque
- Présence de personnes vulnérables (déclarée par utilisateur)

---

## Approche des Damage Functions (Courbes de dommage)

Les **damage functions** (ou courbes de dommage) modélisent la relation entre :
- La **profondeur d'eau** atteinte dans un bâtiment
- Le **pourcentage de dommages** sur les biens

```
Dommage (%)
    100% |                              ___________
         |                         ___/
      80%|                     ___/
         |                 ___/
      60%|             ___/
         |         ___/
      40%|     ___/
         | ___/
      20%|/
         |__________________________ Profondeur eau (cm)
         0   20   40   60   80  100
```

SACI·AI calibre ces courbes sur les **données réelles sénégalaises** collectées via les retours terrain.

---

## Algorithmes

| Algorithme | Rôle | Avantages |
|---|---|---|
| **XGBoost** | Modèle principal de prédiction | Robuste, interprétable, gère données manquantes |
| **LightGBM** | Modèle alternatif / ensemble | Plus rapide, efficace sur grands volumes |
| **Ensemble** | Combinaison des deux | Réduit le biais, améliore la précision |

---

## Boucle d'amélioration continue

```
Cycle mensuel :
1. Collecte des retours terrain (questionnaire in-app)
2. Validation des alertes (bonnes/fausses prédictions)
3. Mise à jour du dataset d'entraînement
4. Réentraînement du modèle
5. Validation des nouvelles performances
6. Déploiement de la nouvelle version
```

---

## Métriques de performance cibles

| Métrique | Cible POC | Cible Phase 3 |
|---|---|---|
| Taux de délivrance des alertes | ≥ 80% | ≥ 90% |
| Précision prédiction (F1) | > 0.75 | > 0.85 |
| Délai d'alerte | ≥ 24h | ≥ 48h |
| Latence génération alerte | < 5 min | < 2 min |

---

## Questions ouvertes (TODO)

- <!-- TODO: DONNÉE MANQUANTE — Définir la granularité spatiale minimale viable (10m? 50m? rue?) -->
- <!-- TODO: DONNÉE MANQUANTE — Identifier les sources de données de hauteur de terrain (MNT) disponibles au Sénégal -->
- <!-- TODO: DONNÉE MANQUANTE — Protocole de collecte des données de calibration des damage functions -->
