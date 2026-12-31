# PLAN : les micro-étapes, partie par partie

Chaque partie se fait dans sa propre conversation Claude, ouverte avec PROMPT.md. On suit toujours le même cycle : rappel théorique, cellules à coller, résultat attendu, constat, commit, vérification.

Les choix marqués « à décider » se prennent avec Claude et se justifient dans le notebook. Les dates supposent que la collecte est finie le 29/12.

## Règles communes de comparaison

- Le score à battre est la baseline : MAE 0,579 (écart-type 0,054), en validation croisée sur le train.
- On garde la même forêt, la même grille et les mêmes 5 blocs que `1_baseline/2_baseline.ipynb`. Seules les variables changent. On garde aussi l'ordre des lignes de `songs_clean.csv`, sinon les blocs changent.
- On compare bloc par bloc : écart moyen et écart-type des 5 écarts.
- **Contrôle de présence** : savoir seulement qu'une chanson a une page Wikipédia fait déjà passer la MAE de 0,579 à 0,561 (gain de 0,018, écart-type 0,015), sans lire un mot du texte. Un texte vide révèle cette absence. On ajoute donc toujours une ligne « baseline + présence » au tableau, comme point de comparaison. Elle sert de contrôle et n'est jamais une variable du modèle.
- `data/processed/scores_baseline.csv` peut changer à la 15e décimale quand on relance la baseline. Dans ce cas : clic droit sur le fichier dans GitHub Desktop, puis `Discard changes`.

---

# Diego : text mining (`3_text_mining/`, branche `diego/text-mining`)

**Entrées** : `textes_chansons.csv` (`texte_creation`, `texte_critiques`), `textes_artistes.csv` (dès qu'il est sur `main`), `songs_clean.csv`, `split.csv`.
**Sortie** : `data/processed/variables_texte.csv`, une ligne par chanson.

## Diego A. Corpus et prétraitement (29/12, environ 2 h) : `1_pretraitement.ipynb`

1. Charger les textes, remplacer les cases vides par `""`, vérifier 947 lignes.
2. Décrire le corpus : provenance, nombre de textes, longueur, textes manquants (énoncé §3.3).
3. À décider : le texte principal. Recommandation : `texte_creation`, complété par `texte_artistes` pour couvrir les chansons sans page. `texte_critiques` reste à part.
4. Nettoyer et découper en mots (tokenisation), sur un exemple d'abord, puis sur tout.
5. Retirer les mots vides et lemmatiser avec spaCy (`en_core_web_sm`). Relire 5 textes avant et après.
6. À décider : quoi faire du titre et du nom de l'artiste dans le texte, car ils permettent de reconnaître la chanson.
7. À décider : les seuils des termes rares et fréquents (`min_df`, `max_df`), calculés sur le train. Montrer la taille du vocabulaire pour plusieurs seuils.
8. Enregistrer `data/processed/textes_propres.csv` (`entity_id`, `texte_brut`, `texte_propre`). BERT utilisera le texte brut, TF-IDF et Doc2Vec le texte propre.

**Commit** : `Prétraitement des textes`. Fichiers : `3_text_mining/1_pretraitement.ipynb`, `3_text_mining/FICHE_ORALE.md`, `data/processed/textes_propres.csv`.

## Diego B. TF-IDF (30/12, environ 1 h 30) : `2_tfidf.ipynb`

1. Recopier la fonction d'évaluation de la baseline et retrouver 0,579. Si le chiffre diffère, s'arrêter.
2. Ajouter la ligne « baseline + présence » et retrouver 0,561.
3. Construire TF-IDF dans le pipeline, pour qu'il se réajuste sur chaque bloc sans voir le bloc évalué.
4. Réduire à quelques dizaines de colonnes (`TruncatedSVD`), car il y a beaucoup plus de mots que de chansons. À décider : combien.
5. Évaluer baseline + TF-IDF, bloc par bloc.
6. Regarder les mots les plus importants : sont-ils sensés, ou trahissent-ils le succès ? S'il reste des mots de succès, prévenir Gauthier.

**Commit** : `TF-IDF évalué sur le train`. Fichiers : `3_text_mining/2_tfidf.ipynb`, `3_text_mining/FICHE_ORALE.md`.

## Diego C. Doc2Vec (30/12, environ 1 h) : `3_doc2vec.ipynb`

1. Entraîner Doc2Vec sur les textes du train uniquement (graine fixée, `workers=1` pour pouvoir reproduire).
2. Vérifier à la main : les textes voisins de 3 chansons connues se ressemblent-ils ?
3. Calculer le vecteur de chaque chanson, puis évaluer baseline + Doc2Vec.
4. Discuter la limite : le corpus est petit pour Doc2Vec.

**Commit** : `Doc2Vec évalué sur le train`. Fichiers : `3_text_mining/3_doc2vec.ipynb`, `3_text_mining/FICHE_ORALE.md`.

## Diego D. BERT figé (30/12 ou 31/12, environ 1 h 30) : `4_bert.ipynb`

1. Encoder les textes bruts avec un modèle `sentence-transformers` anglais, sans l'entraîner. Vérifier la longueur maximale du modèle : la fin des longs textes est coupée.
2. Réduire les colonnes dans le pipeline (`PCA`), puis évaluer baseline + BERT.
3. Réunir le tableau des représentations : baseline, présence, TF-IDF, Doc2Vec, BERT.
4. Tester `texte_critiques` à part, sur la meilleure représentation. Résultat donné comme information, hors du modèle principal.

**Commit** : `BERT figé et comparaison des représentations`. Fichiers : `3_text_mining/4_bert.ipynb`, `3_text_mining/FICHE_ORALE.md`, `data/processed/scores_texte.csv`.

## Diego E. Table finale (31/12, environ 1 h) : `5_variables_texte.ipynb`

À livrer le 31/12 même si le fine-tuning n'est pas fait : Nathan en a besoin le 2/01.

1. Choisir la représentation retenue, d'après la validation croisée seulement.
2. L'ajuster sur tout le train, l'appliquer aux 947 chansons, sans regarder un score sur le test.
3. Enregistrer et contrôler `variables_texte.csv` : 947 lignes, `entity_id` unique et en premier, aucune case vide, colonnes nommées `texte_1`, `texte_2`, etc.
4. Mettre à jour `PASSATION.md`, puis ouvrir la pull request. Gauthier la relit.

**Commit** : `Table des variables de texte`. Fichiers : `3_text_mining/5_variables_texte.ipynb`, `3_text_mining/FICHE_ORALE.md`, `data/processed/variables_texte.csv`, `PASSATION.md`.

## Diego F. Ajout : fine-tuner BERT (à partir du 31/12) : `6_fine_tuning.ipynb`

Un plus cité par l'énoncé (§3.3 et §5), à faire seulement quand E est livré. Nouvelle branche `diego/fine-tuning`.

1. Partir d'un petit modèle (DistilBERT), avec une sortie numérique : log(streams), centré et réduit avec la moyenne du train.
2. Mesurer la durée sur un seul bloc avant de lancer les cinq. Trop long sur le PC : utiliser un GPU Google Colab pour ce seul notebook, et le noter dans `PASSATION.md`.
3. Prédire chaque chanson du train avec un modèle qui ne l'a pas vue (un modèle par bloc). Sinon, la variable contient la réponse.
4. Comparer avec BERT figé, bloc par bloc. Ne pas mettre les modèles entraînés sur le repo.

---

# Nathan : link analysis (`4_link_analysis/`, branche `nathan/link-analysis`)

**Entrées** : `liens_artistes.csv` (`entity_id`, `date_version`, `source`, `cible`), `pages_artistes.csv` (`artiste`, `page`), `artistes_chansons.csv` (`entity_id`, `titre`, `artiste`), `songs_clean.csv`.
**Sortie** : `data/processed/variables_graphe.csv`, une ligne par chanson.

`source` et `cible` sont des titres de pages Wikipédia. Le passage du nom de l'artiste à sa page se fait avec `pages_artistes.csv`. Une même paire revient une fois par chanson : dédoublonner.

Tant que `liens_artistes.csv` n'est pas sur `main`, commencer par l'installation, les slides 4.1 à 4.3 et les scripts `TO_COMPLETE` du cours.

## Nathan A. Définir et construire le graphe (30/12, environ 3 h) : `1_graphe.ipynb`

1. Écrire la définition dans le notebook : un nœud est un artiste, une flèche va de A vers B si la page Wikipédia de A cite B. Dire pourquoi, et comment on rattache un artiste à ses chansons (énoncé §3.4).
2. Charger les liens, retirer les doublons et les boucles, compter nœuds et flèches.
3. Contrôler à la main 20 liens tirés au hasard, en ouvrant les pages.
4. À décider : la date. Un lien écrit après la sortie d'une chanson ne doit pas servir à calculer les variables de cette chanson. Recommandation : pour chaque chanson, un graphe limité aux versions d'avant sa sortie. Le graphe complet sert à la description et à Gephi.
5. À décider : les artistes sans page ou sans lien (nœuds isolés). Les compter.
6. Décrire le graphe : densité, composantes connexes, distribution des degrés.
7. Enregistrer le graphe complet pour Gephi avec `nx.write_gexf`.

**Commit** : `Construction du graphe des artistes`. Fichiers : `4_link_analysis/1_graphe.ipynb`, `4_link_analysis/FICHE_ORALE.md`, `4_link_analysis/graphe_artistes.gexf`.

## Nathan B. Les mesures (30/12 et 31/12, environ 2 h) : `2_mesures.ipynb`

1. Pour chaque mesure, d'abord un petit graphe de 5 nœuds calculé à la main, puis networkx.
2. Degré entrant et sortant.
3. Plus courts chemins. À décider : que faire des artistes qu'on ne peut pas atteindre. La centralité harmonique gère ce cas.
4. Intermédiarité.
5. PageRank (amortissement 0,85). Le recalculer avec le script du cours et vérifier que les deux résultats sont égaux.
6. Ajout : communautés (Louvain, graine fixée) ou HITS.
7. Afficher les 10 premiers artistes de chaque mesure et expliquer les différences.

**Commit** : `Mesures du graphe`. Fichiers : `4_link_analysis/2_mesures.ipynb`, `4_link_analysis/FICHE_ORALE.md`.

## Nathan C. Visualiser dans Gephi (31/12, environ 1 h)

1. Ouvrir `graphe_artistes.gexf` dans Gephi.
2. Disposition ForceAtlas 2, taille des nœuds selon le PageRank, couleur selon la communauté, noms des plus grands nœuds seulement.
3. Exporter l'image, noter les réglages utilisés et écrire trois phrases sur ce qu'on y voit.

**Commit** : `Visualisation Gephi du graphe`. Fichiers : `4_link_analysis/graphe_artistes.gephi`, `4_link_analysis/graphe_artistes.png`, `4_link_analysis/FICHE_ORALE.md`.

## Nathan D. Table finale (31/12, environ 1 h 30) : `3_variables_graphe.ipynb`

1. Calculer les mesures de chaque chanson sur le graphe d'avant sa sortie. À décider : par date exacte ou par mois, selon la durée.
2. À décider : comment passer des artistes à la chanson quand il y en a plusieurs. Recommandation : le maximum et la moyenne.
3. Évaluer baseline + graphe, bloc par bloc, à côté du contrôle « au moins un artiste a une page ».
4. Enregistrer et contrôler `variables_graphe.csv` : 947 lignes, `entity_id` unique et en premier, aucune case vide, colonnes nommées `graphe_...`.
5. Mettre à jour `PASSATION.md`, puis ouvrir la pull request. Gauthier ou Diego la relit.

**Commit** : `Table des variables de graphe`. Fichiers : `4_link_analysis/3_variables_graphe.ipynb`, `4_link_analysis/FICHE_ORALE.md`, `data/processed/variables_graphe.csv`, `PASSATION.md`.

---

# Nathan : modèle enrichi (`5_modele_enrichi/`, branche `nathan/modele-enrichi`)

À commencer quand `variables_texte.csv` et `variables_graphe.csv` sont tous les deux sur `main`.

## Nathan E. Comparer sur le train (2/01, environ 3 h) : `1_comparaison.ipynb`

1. Joindre les tables sur `entity_id`, vérifier 947 lignes et l'ordre, ne garder que le train.
2. Retrouver la baseline : 0,579.
3. Lancer la même grille `GridSearchCV` sur quatre jeux de variables : baseline, + texte, + graphe, + texte et graphe.
4. Tableau des gains bloc par bloc (apport de chaque source, énoncé §3.1), avec le contrôle de présence.
5. Importance des variables par permutation.
6. Choisir le modèle final et l'écrire dans `PASSATION.md` **avant** d'ouvrir le test.

**Commit** : `Comparaison des modèles sur le train`. Fichiers : `5_modele_enrichi/1_comparaison.ipynb`, `5_modele_enrichi/FICHE_ORALE.md`, `data/processed/scores_enrichi.csv`, `PASSATION.md`.

## Nathan F. Ouvrir le test, une seule fois (3/01, environ 2 h) : `2_test_final.ipynb`

1. Vérifier que le choix de la partie E est poussé et que les trois sont d'accord.
2. Entraîner la baseline et le modèle enrichi sur tout le train, puis les évaluer une fois sur les 190 chansons du test. Le résultat ne change plus rien aux choix.
3. Ajout : intervalle de confiance du gain (bootstrap sur les chansons du test).
4. Ajout : où se trompe-t-on le plus (chansons anciennes, sans page, très écoutées) ?
5. Mettre à jour `PASSATION.md` et ouvrir la pull request.

**Commit** : `Évaluation finale sur le test`. Fichiers : `5_modele_enrichi/2_test_final.ipynb`, `5_modele_enrichi/FICHE_ORALE.md`, `data/processed/scores_test.csv`, `PASSATION.md`.

---

# Les trois : rapport et remise

- Sections 1 à 4 et annexes A, B et C : écrites le 31/12 (Gauthier).
- Sections 5 à 7 : chacun rédige la sienne dans le Word dès que son étape est finie, à partir de ses constats. Consignes dans la partie « Rapport » de PASSATION.md.
- 4/01 : section 8 à trois, assemblage et relecture (12 pages au maximum, hors annexes). README qui permet de tout reproduire.
- 5/01 : PDF final `rapport_MLSMM2153_group_6`, remise visée avant 18 h (limite : 21 h).