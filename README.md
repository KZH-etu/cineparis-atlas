# CinéParis Atlas

**Où, quand et comment Paris est-elle filmée ?**
Ce projet applique le processus KDD (*Knowledge Discovery in Databases*) aux lieux de tournage autorisés à Paris
de 2016 à 2025. Il en extrait des indicateurs (groupement, motifs fréquents, prévision temporelle, clustering spatial)
présentés dans un tableau de bord interactif.

> Projet final du cours *Programming for Data Science* (Hugo Alatrista-Salas), ESILV A4, 2026.

## Équipe

| Membre | Rôle |
|---|---|
| Jason ZOH (chef d'équipe) | Exploration et nettoyage (T1), intégration du notebook |
| Yohan ALLOUCHE | Groupement (Q1), Apriori (Q2) |
| Arthur DISERBEAU | Analyse temporelle et prévision Prophet (Q3) |
| Anne-Marie FAYE | DBSCAN (Q4) |
| Lucas GREZES | Dashboard Dash, slides |
| Emma TROTIGNON | Bonus monuments historiques (base Mérimée) |

## Dataset

- **Source :** [Lieux de tournage à Paris](https://opendata.paris.fr/explore/dataset/lieux-de-tournage-a-paris/), Open Data Paris (licence ODbL)
- **Fichier :** `data/raw/lieux-de-tournage-a-paris.csv` (séparateur `;`, 15 852 lignes)
- **Temporel :** dates de début et de fin de tournage
- **Spatial :** coordonnées GPS et arrondissement de chaque lieu
- **Analytique :** type de tournage, titre, réalisateur, producteur
- **Période :** 2016–2025. La Ville ne publie pas les lieux de l'année en cours : en 2026, la dernière année
  complète disponible est 2025, d'où la prévision de 2026 en Q3.

## Analyses

| # | Indicateur | Technique |
|---|---|---|
| Q1 | Arrondissements, types et producteurs les plus actifs | Groupement / agrégation (pandas) |
| Q2 | Arrondissements filmés ensemble par une même production | Apriori + règles d'association |
| Q3 | Évolution et prévision du nombre de tournages mensuels | Décomposition + Prophet |
| Q4 | « Spots » de tournage | DBSCAN (distance haversine) |
| Bonus | Proximité des spots avec les monuments historiques | Dataset externe (base Mérimée) + BallTree |

## Structure du repo

```
cineparis-atlas/
├── data/
│   ├── raw/          # données brutes (Open Data Paris)
│   ├── processed/    # données nettoyées (générées par le notebook)
│   └── external/     # monuments historiques (Mérimée) + limites des arrondissements
├── notebooks/        # notebook final (ZOH_notebook.ipynb)
├── dashboard/        # preuves du dashboard : export HTML + PDF des onglets
├── results/figures/  # graphiques exportés
├── slides/           # présentation (ZOH_slides.pdf + source HTML) et préparation de l'oral
├── PLAN.md           # planning et suivi du projet
└── requirements.txt
```

## Installation & exécution

```bash
python -m venv .venv
.venv\Scripts\activate            # Windows (macOS/Linux : source .venv/bin/activate)
pip install -r requirements.txt
jupyter notebook notebooks/ZOH_notebook.ipynb   # puis « Restart & Run All »
```

Le notebook définit toutes les fonctions puis les appelle depuis le bloc `if __name__ == "__main__":`,
qui lance aussi le tableau de bord Dash sur **http://127.0.0.1:8050**.
Astuce démo : `http://127.0.0.1:8050/#q4` ouvre directement un onglet (`overview`, `q1`, `q2`, `q3`, `q4`, `bonus`).

> **Windows :** ne pas activer le mode UTF-8 de Python (`PYTHONUTF8=1`) : `cmdstanpy` (moteur de Prophet)
> plante en lisant la sortie de la console française.

## Résultats principaux

| | |
|---|---|
| Q1 | Le **16e** est l'arrondissement le plus filmé (1 352 lieux, 9 %) ; un tournage occupe un lieu ~1 jour |
| Q2 | 62 règles d'association ; triangle « carte postale » 8e–16e–7e, axe Opéra–Pigalle–Montmartre (lift 3,3) |
| Q3 | Pic en octobre, arrêt total en avril 2020, creux des JO 2024 ; Prophet + événements : MAE 20 vs 50 (naïf) ; ~910 lieux prévus en 2026 |
| Q4 | 32 hotspots DBSCAN (ε = 100 m, minPts = 40) ; n°1 Sacré-Cœur |
| Bonus | Les hotspots sont 2× plus entourés de monuments que les tournages isolés (médiane 70 m vs 120 m) |

## Livrables

| Fichier | Contenu |
|---|---|
| `notebooks/ZOH_notebook.ipynb` | Notebook complet, exécuté (fonctions + bloc `main` qui lance le dashboard) |
| `slides/ZOH_slides.pdf` | Présentation de 5 minutes (10 slides) |
| `dashboard/ZOH_dashboard.pdf` | Captures des 6 onglets du dashboard en fonctionnement |
| `dashboard/ZOH_dashboard.html` | Copie statique du dashboard, ouvrable sans Python ni internet (cartes en image) |
| `slides/ORAL.md` | Texte de la présentation, procédure de démo, questions-réponses probables |
| `slides/prompteur.html` | Prompteur pour le présentateur : texte à dire par slide, chronomètre calé sur 5 min, version courte |
| `results/figures/*.png` | Figures pour les slides |

## Suivi

Voir [PLAN.md](PLAN.md) ainsi que les [Issues](../../issues) et [Milestones](../../milestones) du repo.
