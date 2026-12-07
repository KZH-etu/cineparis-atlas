# CinéParis Atlas

**Où, quand et comment Paris est-elle filmée ?**
Ce projet applique le processus KDD (*Knowledge Discovery in Databases*) aux lieux de tournage autorisés à Paris
de 2016 à 2025. Il en extrait des indicateurs (groupement, motifs fréquents, prévision temporelle, clustering spatial)
présentés dans un tableau de bord interactif.

> Projet final du cours *Programming for Data Science* (Hugo Alatrista-Salas), ESILV A4, 2026.

## Équipe

| Membre | Rôle |
|---|---|
| Jason ZOH | à compléter |
| Yohan ALLOUCHE | à compléter |
| *3e membre* | à compléter |

## Dataset

- **Source :** [Lieux de tournage à Paris](https://opendata.paris.fr/explore/dataset/lieux-de-tournage-a-paris/), Open Data Paris (licence ODbL)
- **Fichier :** `data/raw/lieux-de-tournage-a-paris.csv` (séparateur `;`, 15 852 lignes)
- **Temporel :** dates de début et de fin de tournage
- **Spatial :** coordonnées GPS et arrondissement de chaque lieu
- **Analytique :** type de tournage, titre, réalisateur, producteur

## Analyses

| # | Indicateur | Technique |
|---|---|---|
| Q1 | Arrondissements, types et producteurs les plus actifs | Groupement / agrégation (pandas) |
| Q2 | Arrondissements filmés ensemble par une même production | Apriori + règles d'association |
| Q3 | Évolution et prévision du nombre de tournages mensuels | Décomposition + Prophet |
| Q4 | « Spots » de tournage | DBSCAN (distance haversine) |
| Bonus | Proximité des spots avec les monuments historiques | Dataset externe |

## Structure du repo

```
cineparis-atlas/
├── data/
│   ├── raw/          # données brutes (Open Data Paris)
│   ├── processed/    # données nettoyées (générées par le notebook)
│   └── external/     # dataset externe (bonus)
├── notebooks/        # notebook final (NomLeader_notebook.ipynb) + brouillons
├── dashboard/        # application Dash
├── results/figures/  # graphiques exportés
├── slides/           # présentation PDF
├── PLAN.md           # planning et suivi du projet
└── requirements.txt
```

## Installation & exécution

```bash
python -m venv .venv
.venv\Scripts\activate            # Windows (macOS/Linux : source .venv/bin/activate)
pip install -r requirements.txt
jupyter notebook notebooks/        # ouvrir le notebook final puis « Restart & Run All »
```

Le notebook définit toutes les fonctions puis les appelle depuis le bloc `if __name__ == "__main__":`,
qui lance aussi le tableau de bord (http://127.0.0.1:8050).

## Suivi

Voir [PLAN.md](PLAN.md) ainsi que les [Issues](../../issues) et [Milestones](../../milestones) du repo.
