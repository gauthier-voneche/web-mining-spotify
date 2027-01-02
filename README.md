# Prédire les streams Spotify avec le web

Projet du groupe 6 pour le cours MLSMM2153 Web Mining (UCLouvain, 2026-2027), réalisé par Gauthier Voneche, Diego Matis et Nathan Marchant. Ce repo accompagne le rapport `rapport_MLSMM2153_group_6.pdf`.

**Question** : des informations trouvées sur le web (textes et liens de Wikipédia) aident-elles à mieux prédire le nombre de streams d'une chanson que ses seules caractéristiques Spotify ?

## Résultats

Erreur moyenne (MAE) sur log(streams), en validation croisée à 5 blocs sur le train. Plus elle est basse, mieux c'est. Le gain est la moyenne des écarts avec la baseline sur les 5 blocs, suivie de leur écart-type.

| Modèle | MAE | Gain sur la baseline |
| --- | --- | --- |
| Médiane (sans modèle) | 0,899 | |
| **Baseline** (variables Spotify) | 0,579 | |
| Contrôle : la chanson a une page Wikipédia | 0,561 | 0,018 ± 0,015 |
| Contrôle : longueur des textes | 0,539 | 0,041 ± 0,028 |
| Baseline + texte (TF-IDF, retenu) | 0,525 | 0,054 ± 0,041 |
| Baseline + texte (BERT) | 0,532 | 0,047 ± 0,030 |
| Baseline + texte (Doc2Vec) | 0,533 | 0,046 ± 0,022 |
| Baseline + graphe | 0,565 | 0,014 ± 0,027 |
| Modèle enrichi (texte + graphe) | à venir | à venir |

Le texte fait mieux que la baseline, mais son avance sur le contrôle de longueur (0,013 ± 0,017) est trop petite pour conclure que le contenu des mots aide. Pour le graphe seul, on ne peut pas conclure non plus.

Évaluation finale sur le test : à venir.

## Installation

Il faut [uv](https://docs.astral.sh/uv/) et [VS Code](https://code.visualstudio.com/) avec les extensions Python et Jupyter. uv installe Python 3.12 et les librairies dans les versions exactes du projet (`uv.lock`).

Récupérer le repo avec [Git](https://git-scm.com/), comme ci-dessous, ou avec le bouton **Code > Download ZIP** sur GitHub. Dans ce second cas, ouvrir un terminal dans le dossier décompressé et lancer seulement `uv sync`.

```bash
git clone https://github.com/gauthier-voneche/web-mining-spotify.git
cd web-mining-spotify
uv sync
```

Ouvrir ensuite le dossier dans VS Code et choisir le noyau `.venv` pour les notebooks.

Sur Mac, il faut une puce Apple et macOS 14 ou plus récent, à cause de la librairie `torch`.

## Reproduire les analyses

Exécuter les notebooks dans cet ordre, chacun de haut en bas. **Les notebooks 3 à 5 (collecte) peuvent être passés** : tous les fichiers qu'ils produisent sont déjà dans le repo.

Les fichiers lus et produits sont dans `data/processed/`, sauf indication contraire. Les durées sont approximatives.

| Ordre | Notebook | Ce qu'il fait | Fichiers lus | Fichiers produits | Durée |
| --- | --- | --- | --- | --- | --- |
| 1 | `1_baseline/1_nettoyage.ipynb` | Nettoie les données, sépare train et test | `data/raw/spotify-2023.csv` | `songs_clean.csv`, `split.csv`, `figures/figure_1_streams.png` | < 1 min |
| 2 | `1_baseline/2_baseline.ipynb` | Entraîne le modèle de référence, sans le web | `songs_clean.csv`, `split.csv` | `scores_baseline.csv` | 1 min |
| 3 | `2_collecte/1_jointure.ipynb` | Trouve la page Wikipédia de chaque chanson | `songs_clean.csv` | `jointure_chansons.csv`, `jointure_passage2.csv`, `pages_chansons.csv`, `artistes_chansons.csv` | longue (web) |
| 4 | `2_collecte/2_textes_chansons.ipynb` | Extrait les textes des chansons, sans les phrases sur leur succès | pages téléchargées par le notebook 3, `pages_chansons.csv`, `songs_clean.csv`, `split.csv` | `textes_chansons.csv` | quelques minutes |
| 5 | `2_collecte/3_artistes.ipynb` | Récupère les pages des artistes d'avant la sortie, leurs textes et leurs liens | `artistes_chansons.csv`, `songs_clean.csv`, `pages_chansons.csv`, `textes_chansons.csv` | `pages_artistes.csv`, `versions_artistes.csv`, `textes_artistes.csv`, `liens_artistes.csv`, `figures/figure_2_collecte.png` | environ 2 h (web) |
| 6 | `3_text_mining/1_pretraitement.ipynb` | Filtre, masque les noms et nettoie les textes | `textes_chansons.csv`, `textes_artistes.csv`, `artistes_chansons.csv`, `split.csv` | `textes_propres.csv` | 1 min |
| 7 | `3_text_mining/2_tfidf.ipynb` | Évalue TF-IDF et les deux contrôles | `textes_propres.csv` et fichiers des notebooks 1 à 5 | aucun | 1 min |
| 8 | `3_text_mining/3_doc2vec.ipynb` | Évalue Doc2Vec | les mêmes | aucun | 3 min |
| 9 | `3_text_mining/4_bert.ipynb` | Évalue BERT et compare toutes les représentations | les mêmes | `scores_texte.csv` | quelques minutes |
| 10 | `3_text_mining/5_variables_texte.ipynb` | Crée les 20 variables de texte du modèle | `scores_texte.csv`, `textes_propres.csv`, `songs_clean.csv`, `split.csv` | `variables_texte.csv` | < 1 min |
| 11 | `4_link_analysis/1_graphe.ipynb` | Construit le graphe des artistes et l'exporte pour Gephi | `liens_artistes.csv`, `versions_artistes.csv`, `pages_artistes.csv` | `4_link_analysis/gephi/graphe_artistes.gexf` | < 1 min |
| 12 | `4_link_analysis/2_variables_graphe.ipynb` | Crée les 10 variables de graphe du modèle | `songs_clean.csv`, `split.csv`, `artistes_chansons.csv`, `pages_artistes.csv`, `versions_artistes.csv`, `liens_artistes.csv` | `variables_graphe.csv` | 1 à 2 min |

Le modèle enrichi et le test final (`5_modele_enrichi`) sont en cours.

Le notebook 9 télécharge le modèle `all-MiniLM-L6-v2` depuis Hugging Face à la première exécution : il faut une connexion internet.

### Visualisation dans Gephi

L'analyse du graphe est faite à la main dans Gephi 0.11.4, à partir de `graphe_artistes.gexf`. Les réglages, les mesures et les images sont dans `4_link_analysis/analyse_gephi.md`. Le projet Gephi est fourni (`4_link_analysis/gephi/graphe_artistes.gephi`). Le modèle n'utilise pas ces mesures : il utilise celles du notebook 12, calculées avec les seuls liens d'avant la sortie de chaque chanson.

### Refaire la collecte (facultatif)

La collecte prend plusieurs heures, car on respecte les limites de Wikipédia. Les pages téléchargées ne sont pas dans le repo.

1. Supprimer `jointure_chansons.csv`, `jointure_passage2.csv` et `versions_artistes.csv` dans `data/processed/`. Ces journaux indiquent les pages déjà faites : sans cela, les notebooks ne téléchargeraient rien.
2. Exécuter les notebooks 3, 4 et 5. Après une coupure, relancer la cellule : elle reprend où elle s'était arrêtée.

### Ce qui peut varier

- **Hasard** : les graines sont fixées (2153 pour le découpage train/test, 42 pour les blocs et les modèles). Sans refaire la collecte, on doit retrouver les scores du tableau.
- **BERT** : de très petits écarts sont possibles d'un ordinateur à l'autre.
- **Gephi** : les communautés et la disposition du graphe peuvent changer un peu à chaque calcul.
- **Collecte** : les pages des chansons sont lues dans leur version du jour, donc quelques textes peuvent changer. Les pages des artistes sont des versions datées, identifiées par leur numéro (`revid`).

## Données

- **Dataset** : [Top Spotify Songs 2023](https://www.kaggle.com/datasets/nelgiriyewithana/top-spotify-songs-2023) (Kaggle, nelgiriyewithana), dans `data/raw/spotify-2023.csv`, à lire avec l'encodage `latin-1`. Après nettoyage, il reste 947 chansons.
- **Identifiant** : `entity_id`, un numéro par chanson, présent dans tous les fichiers par chanson.
- **Textes** : 717 chansons ont un texte tiré de leur page, 749 un texte tiré des pages de leurs artistes, et 868 au moins un des deux.
- **Liens** : 3351 paires différentes entre 399 artistes. Un artiste est relié à un autre si sa page Wikipédia le cite.
- **Source web** : Wikipédia en anglais, licence [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), collectée en décembre 2026. Les adresses des pages sont dans `pages_chansons.csv` et les numéros de version des pages d'artistes dans `versions_artistes.csv`.

## Protocole

- **Cible** : log(streams).
- **Mesure principale** : MAE, avec RMSE et R² à côté.
- **Test** : 20 % des chansons (190), tirées au hasard. Il n'est ouvert qu'une fois, à la fin.
- **Comparaison des modèles** : validation croisée à 5 blocs sur les 757 chansons du train.
- **Modèle** : Random Forest de 200 arbres, avec la même grille de réglages pour la baseline et le modèle enrichi.
- **Fuites de données évitées** : playlists et classements exclus, phrases sur le succès retirées des pages de chansons, pages d'artistes lues dans leur version d'avant la sortie.

## Organisation du repo

```text
data/raw/            dataset Kaggle
data/processed/      fichiers produits par les notebooks
1_baseline/          nettoyage et modèle de référence
2_collecte/          collecte sur Wikipédia
3_text_mining/       TF-IDF, Doc2Vec et BERT
4_link_analysis/     graphe des artistes, mesures et Gephi
5_modele_enrichi/    modèle final et test (en cours)
figures/             figures du rapport
```

Les fichiers `PASSATION.md`, `PLAN.md`, `PROMPT.md` et `CONTEXTE_CLAUDE.md` ont servi à organiser le travail du groupe. Ils ne sont pas nécessaires pour reproduire les analyses.

## Usage de l'intelligence artificielle

Le code des notebooks a été en grande partie généré avec Claude (Anthropic), puis exécuté et relu par nous. Ce README a aussi été rédigé avec son aide. Le détail figure en annexe A du rapport.