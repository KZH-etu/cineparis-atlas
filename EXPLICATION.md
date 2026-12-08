# CinéParis Atlas, en bref

**La question :** où, quand et comment Paris est-elle filmée ?

**Les données :** [Lieux de tournage à Paris](https://opendata.paris.fr/explore/dataset/lieux-de-tournage-a-paris/) (Open Data Paris).
Une ligne = un lieu autorisé pour un film, une série, un téléfilm ou une série web (dates, GPS, arrondissement, réalisateur,
producteur). Il y a 15 852 lignes, et 15 059 après nettoyage. La période va de 2016 à 2025, parce que la Ville ne publie pas l'année en cours.

**Côté machine learning :** du non supervisé pour décrire (Apriori, DBSCAN), et du supervisé pour prévoir 2026 (Prophet, validé sur 2025).

| Requête | Méthode | Résultat clé |
|---|---|---|
| Q1 | `groupby` | Le 16e est le plus filmé (1 352 lieux). Un lieu est occupé 1 jour en médiane. |
| Q2 | Apriori (1 production = 1 panier d'arrondissements) | 62 règles. Le 8e, le 16e et le 7e sont souvent filmés ensemble. La règle 18e + 8e ⇒ 9e a un lift de 3,3. |
| Q3 | Prophet + confinement/JO | Pic en octobre. Erreur de 20 lieux/mois contre 50 pour la référence. Environ 910 lieux prévus en 2026. |
| Q4 | DBSCAN (ε = 100 m, minPts = 40) | 32 spots, n° 1 Sacré-Cœur. 80 % des lieux sont des tournages isolés. |
| Bonus | Monuments historiques (Mérimée) | Les spots sont à 70 m d'un monument, contre 120 m pour les tournages isolés. |

**Conclusion :** Paris est filmée de deux façons. Il y a quelques décors « carte postale » près des monuments, et une longue liste de lieux ordinaires utilisés une seule fois.

**Fichiers :**
- `notebooks/ZOH_notebook.ipynb` : le notebook ;
- `slides/ZOH_slides.pdf` : les slides ;
- `dashboard/ZOH_dashboard.html` : le dashboard, qui s'ouvre sans Python ;
- `slides/ORAL.md` : le texte de l'oral et les questions probables.

**À faire avant l'oral :** chacun lance le notebook une fois (Restart & Run All), ouvre le dashboard sur http://127.0.0.1:8050 et lit `slides/ORAL.md`.
Le prof tire au sort qui fait la démo, et un membre qui ne sait pas répondre coûte -8 au groupe.
