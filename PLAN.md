# Plan & suivi — CinéParis Atlas

> Projet final *Programming for Data Science* (H. Alatrista-Salas) — ESILV A4 S1
> Fenêtre de travail : **lundi 7 déc. → mardi 8 déc. 2026**
> Suivi en temps réel : onglet **Issues** et **Milestones** du repo GitHub (barre de progression par jour).
> Ce fichier donne la vue d'ensemble ; cochez les cases ici **et** fermez l'issue correspondante.

---

## 1. Résumé du projet

| | |
|---|---|
| **Dataset** | [Lieux de tournage à Paris](https://opendata.paris.fr/explore/dataset/lieux-de-tournage-a-paris/) — Open Data Paris |
| **Taille** | 15 852 lieux · 2 293 productions · 2016 → 2025 |
| **Dimension temporelle** | `date_debut`, `date_fin`, `annee_tournage` |
| **Dimension spatiale** | `geo_point_2d` (lat/lon), `ardt_lieu` (arrondissement) |
| **Dimension analytique** | `type_tournage` (long métrage, série TV, série web, téléfilm), `nom_tournage`, `nom_realisateur`, `nom_producteur`, durée |
| **Dataset externe (bonus)** | Monuments historiques (base Mérimée, data.culture.gouv.fr) ou population INSEE par arrondissement |
| **Question directrice** | *Où, quand et comment Paris est-elle filmée — et que nous réserve l'avenir ?* |

## 2. Correspondance barème → livrable

| Barème | Pts | Ce qu'on livre | Technique du cours |
|---|---|---|---|
| T1 Exploration | 2 | `load_data`, `describe_dataset`, `clean_data` + markdown descriptif | Phenomenon, StructuDM (pandas) |
| Q1 Groupement | 1 | Arrondissement le plus filmé, durée moyenne par type, top producteurs | `groupby` / agrégations |
| Q2 Pattern mining | 2 | Apriori : 1 production = 1 panier d'arrondissements → règles d'association (support, confiance, lift) | Learning4data (Apriori), SPM (PrefixSpan en option) |
| Q3 Temporel | 2 | Série mensuelle de tournages → prévision Prophet 12 mois (creux Covid = changepoint) | Visu_Temporal (resample, rolling, Prophet) |
| Q4 Spatial | 2 | DBSCAN (haversine) sur les lieux → « spots » du cinéma + carte | Visu_Dynamics (DBSCAN, choroplèthe) |
| Dashboard | 2 | App Dash : noms des membres + nom du dataset + 4 onglets ; export HTML/PDF | Dash / Plotly |
| GitHub | 1 | Repo public + README informatif | — |
| Oral + démo | 8 | Slides PDF 5 min + démo notebook par un membre tiré au sort | — |
| Bonus | +1 | Croisement avec un dataset externe | — |

### Pénalités à éviter (checklist finale)
- [x] (-2) Code organisé en **fonctions** + repo GitHub avec **README informatif**
- [x] (-2) **Chaque** fonction a son en-tête `# Function / # Input / # Output` + lignes clés commentées
- [x] (-2) Preuve que le **dashboard fonctionne** (HTML ou PDF exporté)
- [x] (-2) **Chaque indicateur** expliqué en markdown (calcul, signification, interprétation)
- [ ] (-8) **Tous les membres présents** et capables de faire la démo
- [x] Toute suppression de colonne / ligne justifiée (commentaire ou markdown)

---

## 3. Planning

**Règle d'or :** dès que T1 (nettoyage) est terminé, Q1 → Q4 avancent **en parallèle**, une personne par requête.
Chacun code dans `notebooks/drafts/<prenom>.ipynb` en partant du `df_clean` commun, puis l'intégrateur fusionne
les fonctions dans le notebook final le jour 2 au matin (fusionner des `.ipynb` dans git est pénible : on évite).

### Jour 1 — lundi 7 déc. : données & requêtes

| # | Tâche | Durée | Responsable | Statut |
|---|---|---|---|---|
| [#1](../../issues/1) | Envoyer le dataset au prof pour **validation** (plan B : DansMaRue Paris) | 15 min | Leader | ☑ |
| [#2](../../issues/2) | Environnement (`requirements.txt`), squelette du notebook (en-tête équipe, imports, `main`) | 45 min | Intégrateur | ☑ |
| [#3](../../issues/3) | **T1** : chargement, `info/dtypes/shape/NaN/ranges`, nettoyage, markdown descriptif | 1 h 30 | Membre A | ☑ |
| [#4](../../issues/4) | **Q1** : requêtes de groupement + graphiques | 1 h | Membre B | ☑ |
| [#5](../../issues/5) | **Q2** : Apriori (mlxtend) sur paniers d'arrondissements + règles + visu | 2 h | Membre C | ☑ |
| [#6](../../issues/6) | **Q3** : série mensuelle, tendance/saisonnalité, Prophet + visu | 2 h | Membre D | ☑ |
| [#7](../../issues/7) | **Q4** : DBSCAN haversine, choix ε/minPts, carte des clusters | 2 h | Membre E | ☑ |
| — | **Fin de journée** : chaque requête produit au moins 1 figure, push sur GitHub | — | Tous | ☑ |

### Jour 2 — mardi 8 déc. : dashboard, livrables & oral

| # | Tâche | Durée | Responsable | Statut |
|---|---|---|---|---|
| [#8](../../issues/8) | **Bonus** : dataset externe (monuments ↔ clusters DBSCAN) | 1 h 30 | Membre E | ☑ |
| [#9](../../issues/9) | **Dashboard Dash** (membres + dataset + 4 onglets) + export HTML/PDF | 2 h | Membre B | ☑ |
| [#10](../../issues/10) | Intégration : toutes les fonctions dans le notebook final, appelées depuis `main`, *Restart & Run All* OK | 1 h 30 | Intégrateur | ☑ |
| [#11](../../issues/11) | Checklist anti-pénalités (en-têtes de fonctions, markdowns indicateurs, README) | 45 min | Membre A | ☑ |
| [#12](../../issues/12) | **Slides PDF** (5 min) : contexte, dataset, 4 requêtes, dashboard, conclusion | 2 h | Membre F / Leader | ☑ |
| [#13](../../issues/13) | **Répétition** : chaque membre fait la démo une fois + préparation Q&A | 1 h | Tous | ☐ |
| [#14](../../issues/14) | Dépôt DVLC : `ZOH_notebook.ipynb`, `ZOH_slides.pdf`, `ZOH_dashboard.pdf/html` | 15 min | Leader | ☐ |

> Avec 3 membres : A = T1 + Q1 + checklist, C = Q2 + Q3, E = Q4 + bonus ; dashboard et slides se répartissent le jour 2.

---

## 4. Détail technique par requête

**T1 — Exploration & nettoyage**
- `load_data(path)` → DataFrame (séparateur `;`)
- `describe_dataset(df)` → nb lignes/colonnes, dtypes, NaN par colonne, min/max par variable
- `clean_data(df)` : parser les dates ; `duree_jours = date_fin - date_debut + 1` ; extraire lat/lon de `geo_point_2d` ;
  supprimer `geo_shape` et `coord_x/coord_y` (redondants, **à justifier**) ; filtrer les points hors de Paris ;
  normaliser `ardt_lieu` ; traiter les doublons.

**Q1 — Groupement** : nombre de tournages par arrondissement (max), durée moyenne par type, top 10 producteurs/réalisateurs.

**Q2 — Pattern mining**
- Transactions : pour chaque `nom_tournage`, l'ensemble des arrondissements utilisés (variante : items = arrondissement + type).
- `mlxtend.frequent_patterns.apriori` → itemsets fréquents → `association_rules` (support, confiance, lift).
- Visu : top règles (barres) ou graphe des règles. Option : PrefixSpan sur la séquence chronologique des arrondissements.

**Q3 — Temporel**
- `resample('MS').size()` sur `date_debut` → série mensuelle ; moyenne mobile (`rolling`) ; décomposition tendance/saison.
- Prophet sur 2016–2024 → comparer à 2025 (validation), puis prévoir 12 mois. Fallback si Prophet ne s'installe pas : `statsmodels` (SARIMAX / Holt-Winters).

**Q4 — Spatial**
- `DBSCAN(metric='haversine')` sur `radians(lat, lon)`, ε ≈ 150–300 m (`eps = mètres / 6 371 000`), `minPts` ≈ 20–50.
- Indicateurs : nombre de clusters, % de bruit, taille et centroïde de chaque cluster.
- Carte Plotly `scatter_mapbox` / Folium ; option : choroplèthe par arrondissement.

**Bonus** : distance de chaque centroïde de cluster au monument historique le plus proche → « les hotspots du cinéma sont-ils touristiques ? »

---

## 5. Journal de bord

| Date | Fait | Bloquants / décisions |
|---|---|---|
| 07/12 | Lecture du sujet et des cours, choix du dataset et du nom, création du repo, plan | Dataset en attente de validation par le prof |
| 07/12 | #2 environnement OK (Prophet 1.5 s'installe sous Python 3.13, pas besoin de fallback) ; #3 exploration + nettoyage : 15 852 → 15 059 lignes (762 doublons, 8 dates inversées, 23 hors Paris), `data/processed/tournages_clean.csv` partagé | `coord_x/coord_y` mélangent WGS84 et Lambert-93 → on utilise `geo_point_2d`. Notebook en anglais (cours en anglais). Nom provisoire `CineParisAtlas_notebook.ipynb` en attendant le choix du leader |
| 07/12 | #4–#7 : Q1 groupement (16e = max, 1 352 lieux ; choroplèthe), Q2 Apriori (2 084 productions, 62 règles, triangle 8e–16e–7e), Q3 Prophet + événements Covid/JO (MAE 20,4 vs 50 pour le naïf saisonnier ; ~910 lieux prévus en 2026), Q4 DBSCAN ε=100 m / minPts=40 (32 hotspots, Sacré-Cœur n°1) ; figures PNG dans `results/figures/` | Normalisation des accents ajoutée (doublons de producteurs). Bug Prophet si `PYTHONUTF8=1` (cmdstanpy + console FR) : ne pas activer le mode UTF-8 |
| 07/12 | #8 bonus Mérimée (1 889 monuments ; hotspots à 70 m vs 120 m d'un monument ; Spearman 0,03 par arrondissement) ; #9 dashboard Dash 6 onglets, Q1/Q2/Q4 recalculés en direct, export HTML + PDF des captures | Dashboard testé : callbacks < 0,5 s. Reste : 3e membre, choix du leader (renommage des livrables), slides, répétition, dépôt DVLC |
| 08/12 | Équipe : Jason ZOH (chef), Yohan ALLOUCHE, Arthur DISERBEAU, Anne-Marie FAYE. Livrables renommés `ZOH_*` ; #11 checklist : 49 fonctions avec en-tête (5 callbacks/helpers complétés), notebook ré-exécuté sans erreur ; #12 slides `ZOH_slides.pdf` (10 slides, 5 min) + `slides/ORAL.md` (texte, démo, Q&A) ; dashboard PDF régénéré avec les noms | 4e membre ajouté partout (notebook, dashboard, README, slide 1, répartition de l'oral). Reste : répétition (#13), dépôt DVLC (#14) |
| 08/12 | Copie HTML du dashboard refaite : même bandeau, indicateurs et 6 onglets que le dashboard Dash ; cartes intégrées en image et plotly.js inclus (s'ouvre sans Python ni internet). Note sur la période 2016–2025 ajoutée (notebook, README, ORAL) | Les cartes MapLibre restent blanches quand un HTML est ouvert depuis le disque (`file://`), d'où les images. La Ville ne publie pas l'année en cours : 2025 est la dernière année disponible |
| 08/12 | 5e membre ajouté : Lucas GREZES (notebook, dashboard, README, slide 1, répartition de l'oral) ; `EXPLICATION.md` pour l'équipe | — |
| 10/12 | Nom corrigé : Arthur DISERBEAU. 6e membre ajouté : Emma TROTIGNON (bonus monuments, slide 8 à l'oral) dans le notebook, le dashboard, le README, la slide 1 et `ORAL.md` ; PDF des slides et du dashboard régénérés ; `slides/prompteur.html` pour le présentateur | — |
| 08/12 | Dashboard « salle de cinéma » animé (Dash + copie HTML) : intro compte à rebours → clap → rideaux (passable, bouton *Replay intro*), bandeau marquee + pellicule défilante (chiffres par type de production), KPI en tickets avec compteurs, onglets en pellicule, effet projecteur à l'ouverture d'un onglet, bobine pendant les recalculs Q2/Q4. Mêmes données, figures et tableaux ; PDF du dashboard régénéré | Animations coupées si « réduire les animations » est actif ou à l'impression. `slides/img/dashboard_q4.png` montre encore l'ancien look |
| | | |
