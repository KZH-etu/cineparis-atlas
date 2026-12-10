# Préparation de l'oral — CinéParis Atlas

> Barème : **8 points** sur 20 (présentation de 5 min + démo + questions).
> Le membre qui fait la démo est **tiré au sort juste avant** : chacun doit savoir tout lancer et tout expliquer.
> Un membre absent ou incapable de répondre coûte **-8 points** au groupe.

## 1. Déroulé des 5 minutes (`ZOH_slides.pdf`)

Les slides sont en anglais, comme le notebook et le cours. Le texte ci-dessous est une base à dire avec vos mots, pas à
lire. Répartition proposée, environ 1 minute par personne (30 s pour Anne-Marie et Emma) (à adapter) :
- **Jason** (slides 1, 2) : introduction et données.
- **Yohan** (slides 3, 4) : Q1 et Q2.
- **Arthur** (slides 5, 6) : série temporelle et prévision.
- **Anne-Marie** (slide 7) : Q4.
- **Emma** (slide 8) : bonus monuments.
- **Lucas** (slides 9, 10) : dashboard et conclusion.

| # | Slide | Durée | Ce qu'il faut dire |
|---|---|---|---|
| 1 | Titre | 15 s | *We are CinéParis Atlas. Our question: where, when and how is Paris filmed? We used the open dataset of every filming permit granted in Paris since 2016.* |
| 2 | Dataset & KDD | 35 s | *One row is one filming location: 15,852 rows with a date, a GPS point and a production. We followed the KDD process. Cleaning removed 762 duplicates, 8 rows with inverted dates and 23 points outside Paris, so 15,059 rows remain.* |
| 3 | Q1 | 30 s | *Grouping by arrondissement: the 16th is the most filmed, with 1,352 locations. A location is usually used for one day. The director ranking shows a series effect: Emily in Paris alone has 140 locations.* |
| 4 | Q2 | 35 s | *Each production is a basket of arrondissements. Apriori finds 62 rules. The 8th, 16th and 7th form a "postcard" triangle, and 18th + 8th ⇒ 9th has a lift of 3.3: three times more often than chance.* |
| 5 | Q3 série | 30 s | *Monthly series: October is the peak, and there are two shocks, zero locations in April 2020 and almost none during the 2024 Olympics.* |
| 6 | Q3 prévision | 35 s | *We trained Prophet on 2016–2024 and tested it on 2025. Adding the lockdown and the Olympics as events divides the error by 2.5 compared with the naive baseline. Forecast for 2026: about 910 locations.* |
| 7 | Q4 | 35 s | *DBSCAN with the haversine distance, eps = 100 m and minPts = 40, chosen with the k-distance graph. We find 32 hotspots, led by Sacré-Cœur. 80 % of locations are one-off shoots.* |
| 8 | Bonus | 30 s | *We crossed the hotspots with 1,894 historic monuments. Hotspot shoots are 70 m from a monument, against 120 m for isolated shoots. But by arrondissement there is no correlation.* |
| 9 | Dashboard | 20 s | *All results are in a Dash dashboard launched by the main block. Q1, Q2 and Q4 are recomputed live; we will show it in the demo.* |
| 10 | Conclusion | 25 s | *Paris is filmed in two ways: a few postcard sets near monuments, and a long tail of ordinary places. This can help the Mission Cinéma plan permits.* |

Total ≈ 4 min 50. Chronométrez une répétition complète : si vous dépassez 5 min, raccourcissez les slides 2 et 6.

## 2. Démo : procédure (à tester sur l'ordinateur de la soutenance)

1. Ouvrir un terminal dans `cineparis-atlas/` et lancer `.venv\Scripts\activate`.
   Si le dossier vient d'être cloné : `python -m venv .venv` puis `pip install -r requirements.txt` (prévoir 5 min, à faire **avant** le cours).
2. **Ne pas activer `PYTHONUTF8=1`**, sinon Prophet plante sous Windows.
3. `jupyter notebook notebooks/ZOH_notebook.ipynb` puis **Kernel → Restart & Run All**. Compter environ 1 à 2 minutes : pendant ce
   temps, commentez le début du notebook (équipe, dataset, tableau des décisions de nettoyage).
4. Parcours conseillé : en-tête → `clean_data` + tableau des lignes supprimées → une requête au choix du prof
   (montrer : la fonction et son en-tête `# Input / # Output`, le markdown « Indicators », la figure, l'interprétation).
5. Fin du notebook : le bloc `main` affiche `Dash app running on http://127.0.0.1:8050/`. Ouvrir l'adresse.
   Démo en direct dans l'onglet **Q4** : passer ε de 100 à 300 m, montrer qu'un cluster géant avale presque tout Paris
   (12 584 lieux), puis revenir à 100 m. C'est la meilleure justification du paramètre.
6. **Plan B** si quelque chose plante : ouvrir `dashboard/ZOH_dashboard.html` (fonctionne sans Python ni internet ; les
   cartes y sont des images) ou `dashboard/ZOH_dashboard.pdf`.

## 3. Questions probables et réponses

### Données et nettoyage
- **Pourquoi ce dataset ?** Il a les trois dimensions demandées (temporelle : dates ; spatiale : GPS et arrondissement ;
  analytique : type, réalisateur, producteur). Il est public, récent (2016–2025) et peu utilisé.
- **Pourquoi avoir supprimé `coord_x` / `coord_y` ?** Les deux colonnes mélangent deux systèmes de coordonnées (WGS84 et
  Lambert-93) selon les lignes. `geo_point_2d` donne la latitude et la longitude de façon cohérente.
- **Qu'est-ce qu'un doublon ici ?** Deux lignes identiques sur toutes les colonnes sauf l'identifiant `id_lieu` (même
  production, même adresse, mêmes dates). Les garder compterait deux fois le même lieu.
- **Pourquoi enlever les accents des noms ?** Un même producteur était écrit avec et sans accent, ce qui créait de faux
  doublons dans les classements. Normalisation Unicode NFKD et passage en majuscules.
- **Pourquoi s'arrêter à 2025 alors qu'on est en 2026 ?** La Ville de Paris ne publie pas les lieux de tournage de
  l'année en cours (c'est écrit dans la description du dataset sur Open Data Paris). 2025 est donc la dernière année
  complète disponible, et c'est justement pour ça que Q3 prévoit 2026.
- **Et le code postal 75116 ?** C'est la partie nord du 16e : on le remplace par 16.

### Q1 — Groupement
- **Calcul :** `groupby` sur l'arrondissement, puis `size` (nombre de lieux) et `nunique` (nombre de productions).
- **Pourquoi le 16e ?** C'est un grand arrondissement résidentiel avec des rues haussmanniennes, Trocadéro et la vue sur la
  tour Eiffel. Il gagne par sa taille et son nombre de lieux, pas grâce à un seul spot (voir Q4).

### Q2 — Apriori
- **Transaction et item :** une production = un panier ; les items = les arrondissements où elle a tourné (2 084 paniers).
- **Support :** part des productions qui contiennent l'ensemble. {8e, 16e} = 12 % des productions.
- **Confiance de A ⇒ B :** parmi les productions qui contiennent A, part qui contient aussi B. 15e + 8e ⇒ 16e = 76 %.
- **Lift :** confiance divisée par le support de B. Lift > 1 : A et B vont ensemble plus souvent que le hasard.
  Lift de 3,3 : trois fois plus souvent que le hasard.
- **Pourquoi ces seuils (3 %, 40 %, 1,5) ?** Avec un support plus bas, on obtient des centaines de règles peu fiables. Les
  seuils gardent 62 règles lisibles. Le dashboard permet de les modifier en direct.

### Q3 — Temporel
- **Pourquoi Prophet ?** Il gère la tendance, la saisonnalité annuelle et les événements exceptionnels. Il est vu en cours.
- **Pourquoi multiplicatif ?** L'amplitude saisonnière diminue quand le niveau baisse : la saisonnalité est
  proportionnelle au niveau.
- **Les régresseurs d'événements ?** Le confinement de 2020 et les JO de 2024 sont des chutes connues et exceptionnelles. Sans
  eux, Prophet les prend pour de la saisonnalité ou pour une tendance. MAE : 26,6 sans les événements, 20,4 avec.
- **Pourquoi une baseline naïve saisonnière ?** Elle sert de référence minimale : « 2025 = 2024 ». Un modèle utile doit faire
  mieux qu'elle (50 de MAE).
- **MAE :** erreur absolue moyenne, en nombre de lieux par mois.
- **Pourquoi la prévision 2026 baisse-t-elle ?** Prophet prolonge la tendance à la baisse observée depuis 2016. L'intervalle à
  80 % est large, donc c'est un ordre de grandeur.

### Q4 — DBSCAN
- **Pourquoi DBSCAN et pas K-means ?** On ne connaît pas le nombre de clusters. Les spots ont des formes quelconques (un pont,
  une place). DBSCAN isole le bruit (les tournages uniques), ce que K-means ne sait pas faire.
- **Haversine :** distance sur la sphère terrestre. Elle demande des coordonnées en radians, donc ε = 100 m / 6 371 000.
- **Choix de ε et minPts :** graphe des k-distances (k = 40) et grille de paramètres. À 300 m (ou 200 m avec minPts = 20),
  un cluster géant regroupe 11 000 à 14 000 lieux sur 15 059. À 100 m et 40 points, on obtient 32 spots précis. 40 tournages ≈ 4 par an sur 10 ans.
- **80 % de bruit, c'est un problème ?** Non, c'est un résultat : la plupart des tournages ont lieu dans un endroit utilisé
  une seule fois (un appartement, une boutique).

### Bonus
- **Données :** base Mérimée du ministère de la Culture, filtrée sur Paris (1 894 monuments).
- **Méthode :** `BallTree` avec la métrique haversine pour trouver le monument le plus proche de chaque lieu et compter les
  monuments à moins de 200 m.
- **Pourquoi Spearman ?** Il compare des rangs : il est robuste aux valeurs extrêmes et adapté à seulement 20 arrondissements.
- **Limite :** les monuments et les spots sont tous deux au centre de Paris. On montre une proximité, pas une causalité.

### Code et livrables
- **Organisation :** chaque étape est une fonction avec un en-tête `# Function / # Input / # Output`, appelée depuis le bloc
  `if __name__ == "__main__":`, qui lance aussi le dashboard.
- **Où sont expliqués les indicateurs ?** Chaque requête a un markdown « Indicators » (calcul et signification) et un
  markdown « Interpretation ».
- **Rôle de chacun :** préparez une phrase personnelle sur ce que vous avez fait et compris. Le prof la demande souvent.
