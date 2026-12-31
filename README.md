# Prédire les streams Spotify avec le web

Projet de groupe du cours MLSMM2153 Web Mining (UCLouvain, 2026-2027), réalisé par Gauthier Voneche, Diego Matis et Nathan Marchant.

**Question** : des informations trouvées sur le web (textes et liens de Wikipédia) aident-elles à mieux prédire le nombre de streams d'une chanson que ses seules caractéristiques Spotify ?

## Installation

Il faut [uv](https://docs.astral.sh/uv/), qui installe Python et les librairies dans les versions exactes du projet (`uv.lock`).

```bash
git clone https://github.com/gauthier-voneche/web-mining-spotify.git
cd web-mining-spotify
uv sync
```

Ouvrir ensuite le dossier dans VS Code et choisir le noyau `.venv` pour les notebooks.

## Reproduire les analyses

Exécuter les notebooks dans cet ordre, chacun de haut en bas. Les figures 1 et 2 du rapport sont produites à la fin des notebooks 1 et 5, dans `figures/`.

| Ordre | Notebook | Ce qu'il fait | Fichiers produits dans `data/processed/` |
| --- | --- | --- | --- |
| 1 | `1_baseline/1_nettoyage.ipynb` | Nettoie les données et sépare train et test | `songs_clean.csv`, `split.csv` |
| 2 | `1_baseline/2_baseline.ipynb` | Entraîne le modèle de référence, sans le web | `scores_baseline.csv` |
| 3 | `2_collecte/1_jointure.ipynb` | Trouve la page Wikipédia de chaque chanson | `jointure_chansons.csv`, `jointure_passage2.csv`, `pages_chansons.csv`, `artistes_chansons.csv` |
| 4 | `2_collecte/2_textes_chansons.ipynb` | Extrait les textes des chansons, sans les phrases sur leur succès | `textes_chansons.csv` |
| 5 | `2_collecte/3_artistes.ipynb` | Récupère les pages des artistes d'avant la sortie, leurs textes et leurs liens | `pages_artistes.csv`, `versions_artistes.csv`, `textes_artistes.csv`, `liens_artistes.csv` |

Les étapes suivantes (`3_text_mining`, `4_link_analysis`, `5_modele_enrichi`) sont en cours.

### Sans refaire la collecte (conseillé)

Tous les fichiers produits sont dans le repo. On peut donc passer les notebooks 3 à 5 et utiliser directement les fichiers de `data/processed/`.

### En refaisant la collecte

La collecte prend plusieurs heures, car on respecte les limites de Wikipédia. Les pages téléchargées ne sont pas dans le repo.

1. Supprimer `jointure_chansons.csv`, `jointure_passage2.csv` et `versions_artistes.csv` dans `data/processed/`. Ces journaux indiquent les pages déjà faites : sans cela, les notebooks ne téléchargeraient rien.
2. Exécuter les notebooks 3, 4 et 5. Après une coupure, relancer la cellule : elle reprend où elle s'était arrêtée.

Les pages des chansons sont lues dans leur version du jour, donc quelques textes peuvent changer légèrement. Les pages des artistes sont des versions datées, identifiées par leur numéro (`revid`).

## Données

- **Dataset** : [Top Spotify Songs 2023](https://www.kaggle.com/datasets/nelgiriyewithana/top-spotify-songs-2023), dans `data/raw/spotify-2023.csv`. Après nettoyage, il reste 947 chansons.
- **Identifiant** : `entity_id`, un numéro par chanson, présent dans tous les fichiers par chanson.
- **Textes** : 717 chansons ont un texte tiré de leur page, 749 un texte tiré des pages de leurs artistes, et 868 au moins un des deux.
- **Liens** : 3351 paires différentes entre 399 artistes. Un artiste est relié à un autre si sa page Wikipédia le cite.

## Protocole

- **Cible** : log(streams).
- **Mesure principale** : MAE, avec RMSE et R² à côté.
- **Test** : 20 % des chansons (190), tirées au hasard avec la graine 2153. Il n'est ouvert qu'une fois, à la fin.
- **Comparaison des modèles** : validation croisée à 5 blocs sur les 757 chansons du train (`KFold`, graine 42).
- **Modèle** : Random Forest de 200 arbres, avec la même grille de réglages pour la baseline et le modèle enrichi.
- **Fuites de données évitées** : playlists et classements exclus, phrases sur le succès retirées des pages de chansons, pages d'artistes lues dans leur version d'avant la sortie.

## Résultats

| Modèle | MAE sur log(streams), validation croisée |
| --- | --- |
| Médiane | 0,899 |
| Baseline (Random Forest) | 0,579 ± 0,054 |
| Modèle enrichi | à venir |

## Sources

- Dataset : Top Spotify Songs 2023 (Kaggle, nelgiriyewithana).
- Textes et liens : Wikipédia en anglais, licence [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), collectés en décembre 2026. Les adresses des pages sont dans `data/processed/pages_chansons.csv` et les numéros de version des pages d'artistes dans `data/processed/versions_artistes.csv`.