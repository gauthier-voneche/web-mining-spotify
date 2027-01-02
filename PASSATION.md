# PASSATION

## Décisions figées (ne pas modifier sans accord des trois)
- Dataset : https://www.kaggle.com/datasets/nelgiriyewithana/top-spotify-songs-2023
- Fichier : data/raw/spotify-2023.csv (lire avec encoding='latin-1')
- Cible : log(streams)
- Identifiant d'entité : entity_id (un numéro par couple track_name + artist(s)_name), dans data/processed/songs_clean.csv
- Métrique : MAE sur log(streams), avec RMSE et R² à côté
- Découpage train/test : 80/20 aléatoire, graine 2153, dans data/processed/split.csv. Le test n'est ouvert qu'une fois, dans 5_modele_enrichi
- Comparaison des modèles : validation croisée sur le train, KFold(5, shuffle=True, random_state=42), moyenne et écart-type
- Modèle : Random Forest dans un pipeline, même grille GridSearchCV pour la baseline et le modèle enrichi
- Variables exclues : playlists et charts (inconnues avant le succès, donc fuite)

## Répartition
- 1_baseline, 2_collecte : Gauthier
- 3_text_mining : Diego
- 4_link_analysis, 5_modele_enrichi : Nathan
- Rapport : les trois

## État du projet
- Dataset réservé sur Moodle le 23/12. Repo prêt le 25/12.
- Environnement : VS Code + uv. Après un Pull, lancer « uv sync » dans le terminal, puis choisir le noyau .venv.
- Protocole fixé le 25/12. Nettoyage et découpage terminés (Gauthier) : songs_clean.csv (947 chansons) et split.csv (757 train, 190 test).
- Baseline terminée (Gauthier) : Random Forest de 200 arbres, min_samples_leaf=10, max_features=1.0. MAE 0,579 (écart-type 0,054) en validation croisée, contre 0,899 pour la médiane. Scores par bloc dans data/processed/scores_baseline.csv.
- Grille à réutiliser telle quelle pour le modèle enrichi : min_samples_leaf 1, 5, 10, 20 et max_features 0.33, 0.5, 1.0.
- Méthode GitHub : une branche par personne (prenom/etape), uniquement dans son dossier. Fin d'étape = PASSATION.md à jour puis pull request relue par un autre membre. Toutes les librairies sont déjà installées : ne pas faire de « uv add » sur sa branche, demander à Gauthier.
- Jointure Wikipédia terminée (Gauthier) : 717 chansons sur 947 ont leur page (pages_chansons.csv), 0 erreur sur 30 contrôlées à la main.
- Textes des chansons prêts (Gauthier) : data/processed/textes_chansons.csv, une ligne par chanson, en anglais. texte_creation est le texte principal. texte_critiques est écrit après la sortie : à tester séparément.
- Les cases vides sont lues comme NaN : utiliser fillna(""). Ne pas utiliser la présence d'une page ni la longueur du texte comme variables, elles sont liées au succès.
- Textes des artistes prêts (Gauthier) : data/processed/textes_artistes.csv (entity_id, texte_artistes), une ligne par chanson. C'est l'introduction Wikipédia de chaque artiste, dans la version en ligne avant la sortie. 749 chansons en ont un. Les succès passés de l'artiste y sont permis, car ils étaient connus avant la sortie.
- Couverture des textes : 598 chansons ont les deux textes, 119 seulement celui de la chanson, 151 seulement celui des artistes, 79 aucun.
- Text mining terminé (Diego) : prétraitement, TF-IDF, Doc2Vec et BERT figé dans 3_text_mining. Scores par bloc dans data/processed/scores_texte.csv.
- Variables de texte prêtes (Diego) : data/processed/variables_texte.csv, 947 lignes, entity_id et 20 colonnes texte_1 à texte_20, aucune case vide. TF-IDF résumé en 20 colonnes, ajusté sur le train seulement. 79 chansons sans texte ont 0 partout. Attention : cette table est ajustée sur tout le train, alors que le score de 0,525 vient d'un TF-IDF réajusté dans chaque bloc. Pour la validation croisée de 5_modele_enrichi, remettre TF-IDF et TruncatedSVD dans le pipeline, à partir de textes_propres.csv (code dans 2_tfidf.ipynb). La table sert pour le test final.
- Apport du texte sur le train, en validation croisée : MAE de 0,525 contre 0,579, gain moyen de 0,054 (écart-type 0,041).
- Contrôle de longueur (Diego) : ajouter seulement le nombre de mots des textes donne déjà 0,539. Le gain du texte sur ce contrôle est de 0,013 (écart-type 0,017) : on ne peut pas conclure que le contenu des mots aide. À afficher à côté du contrôle de présence dans 5_modele_enrichi, sans l'utiliser comme variable.
- Limite du masquage : le nom de scène et le titre sont masqués, mais certains indices restent (vrai nom de l'artiste, titres d'albums). Le texte peut donc encore reconnaître un artiste.
- texte_critiques testé à part : aucun gain (MAE de 0,571 seul, 0,526 avec le texte principal).
- Liens entre artistes prêts (Gauthier) : data/processed/liens_artistes.csv (entity_id, date_version, source, cible), 12 497 lignes, soit 3351 paires différentes entre 399 artistes. source et cible sont des titres de page Wikipédia : la correspondance avec les noms du dataset est dans pages_artistes.csv. 688 chansons ont au moins un lien.
- Limites de la collecte : certaines dates de sortie du dataset sont fausses, certaines reprises mènent à la page de la chanson originale, et les versions d'une même chanson partagent la même page.
- Collecte terminée le 29/12.
- Rapport : document Word partagé du groupe 6. Chacun rédige ses sections avec les styles du document (Normal, Titre 1, Titre 2, Légende), sans mise en forme à la main.
- Budget de pages : introduction 0,5 ; données 1 ; protocole et baseline 1,5 ; collecte 2 (Gauthier) ; Text Mining 2,25 (Diego) ; Link Analysis 2 ; modèle enrichi 1,5 (Nathan) ; discussion 0,75 (les trois).
- Figures du rapport : enregistrées dans figures/ par le notebook qui les produit, en 300 dpi, couleur #0F4761, 16 cm de large, police Calibri 9.
- Usage de l'IA : chacun note ce que Claude a fait dans son étape, pour l'annexe A. Dans chaque notebook : une ligne sous le titre et un encadré en bas (modèle dans 1_baseline/1_nettoyage.ipynb).
- Graphe des artistes terminé (Nathan) : 399 artistes et 3 351 flèches (A vers B si la page de A cite B). Description, mesures et communautés dans 4_link_analysis/analyse_gephi.md, image dans 4_link_analysis/images/graphe.png. Ce document remplace le notebook 2_mesures.ipynb prévu dans PLAN.md.
- Variables de graphe prêtes (Nathan) : data/processed/variables_graphe.csv, 947 lignes, entity_id et 10 colonnes graphe_..., aucune case vide. Chaque chanson utilise seulement les versions de pages d'avant sa sortie. 251 chansons ont 0 partout, car aucun de leurs artistes n'était dans le graphe.
- Apport du graphe sur le train, en validation croisée : MAE de 0,565 contre 0,579, gain moyen de 0,014 (écart-type 0,027), positif sur 4 blocs sur 5. On ne peut pas conclure. Les deux contrôles sur les artistes (avoir une page, être dans le graphe) n'apportent rien (gains de 0,000 et -0,002). Le graphe ne fait pas mieux que le contrôle « page de la chanson » (0,561).
- Contrôle des liens : 20 liens tirés au hasard et ouverts à la main, 20 corrects.

## Consignes pour le relais suivant
- Pour commencer : suivre PLAN.md, une conversation Claude par partie, ouverte avec PROMPT.md. Les règles de Claude sont dans CONTEXTE_CLAUDE.md.
- Diego (3_text_mining, branche diego/text-mining) : utiliser texte_creation comme texte principal et livrer variables_texte.csv le 31/12, avant de tenter le fine-tuning.
- Nathan (5_modele_enrichi, branche nathan/modele-enrichi) : joindre variables_texte.csv et variables_graphe.csv sur entity_id, les 2 et 3/01. Ne pas utiliser les scores de Gephi comme variables : ils contiennent des liens postérieurs à la sortie.
- Piège 1 : savoir seulement qu'une page existe fait déjà gagner 0,018 de MAE (0,579 à 0,561 ; RMSE 0,724 ; R² 0,559). Le calcul est en 2.8 de 2_collecte/2_textes_chansons.ipynb. Toujours comparer à ce contrôle avant de dire que le texte ou le graphe aide.
- Piège 2 : un lien daté d'après la sortie d'une chanson ne doit pas servir à calculer les variables de cette chanson.
- Piège 3 : garder l'ordre des lignes de songs_clean.csv, sinon les 5 blocs changent et la comparaison n'est plus valable.
- Librairie manquante : ne pas faire de « uv add », demander à Gauthier.


## Rapport : consignes pour les sections 5 à 8
Les sections 1 à 4 et les annexes A, B et C sont écrites dans le Word (Gauthier, 31/12). Il reste la section 5 (Diego), les sections 6 et 7 (Nathan) et la section 8 (les trois). Pour commencer : prompt 4 de PROMPT.md.

### Contenu attendu (les sous-titres sont une proposition)
- **5. Text Mining, 2,25 pages (Diego)**
  - 5.1 Corpus : taille, provenance, critères de sélection, qualité. La collecte est décrite en section 4 : y renvoyer sans la répéter.
  - 5.2 Prétraitement : nettoyage, tokenisation, lemmatisation, mots vides, termes rares ou fréquents. Justifier chaque choix et chaque seuil.
  - 5.3 Représentations : TF-IDF, Doc2Vec et BERT, avec leurs réglages (et le fine-tuning s'il est fait).
  - 5.4 Résultats : un tableau avec la baseline (0,579), le contrôle de présence (0,561), le contrôle de longueur et les représentations, puis celle qui est retenue et pourquoi.
- **6. Link Analysis, 2 pages (Nathan)**
  - 6.1 Définition du graphe : nœuds, flèches, origine des liens, rattachement aux chansons.
  - 6.2 Mesures : degré, plus courts chemins, intermédiarité, PageRank, et ce que chacune apporte ici.
  - 6.3 Visualisation : l'image Gephi, lisible une fois imprimée, et ce qu'on y voit.
  - 6.4 Variables du modèle : passage des artistes à la chanson, liens postérieurs à la sortie écartés, apport du graphe seul.
- **7. Modèle enrichi et résultats, 1,5 page (Nathan)**
  - 7.1 Comparaison : même algorithme, même partition, même métrique, même grille. Seules les variables changent.
  - 7.2 Apport de chaque source : un tableau avec baseline, + texte, + graphe, + les deux et le contrôle de présence, avec le gain moyen et son écart-type sur les 5 blocs.
  - 7.3 Évaluation sur le test : baseline et modèle enrichi, une seule fois.
  - 7.4 Variables importantes et erreurs du modèle.
- **8. Discussion et conclusion, 0,75 page (les trois)** : réponse à la question de recherche, limites, suites possibles.

### Règles de fond
- Justifier chaque choix de méthode en une phrase. Chaque chiffre vient d'un notebook du repo.
- Comparer tout gain à la baseline et au contrôle de présence. Si le gain est plus petit que son écart-type, écrire « on ne peut pas conclure ». Un enrichissement sans gain reste un résultat valable.
- Garder les mots des sections 1 à 4 : chanson, jeu de données, train, test, blocs, baseline, modèle enrichi. Écrire avec « nous », au présent, en phrases courtes.
- Le rapport doit se lire sans les annexes. Respecter son nombre de pages : avec la page de garde, on arrive juste à 12.

### Mise en page
- Texte en style Normal. Titre 1 pour la section, Titre 2 pour 5.1, 5.2, etc. Pas de saut de page entre les sections, pas de phrase en gras en début de paragraphe.
- Tableaux : Calibri 9, à gauche, 0 pt après, de marge à marge, mêmes couleurs que le tableau 3. Légende au-dessus.
- Figures : de marge à marge, dans leur propre paragraphe. Légende en dessous.
- Légendes en style Légende : « Tableau 4. … », « Figure 3. … ». Les numéros continuent après le tableau 3 et la figure 2, dans l'ordre du document. Citer chaque tableau et chaque figure dans le texte.
- Nombres à la française (0,579), 3 décimales pour les scores.

### Annexes
- Annexe A (usage de l'IA) : Diego remplit la ligne « Text Mining » du tableau A1, Nathan les lignes « Link Analysis » et « Modèle enrichi ». À gauche, ce que Claude a produit. À droite, ce qu'on a choisi, exécuté, vérifié, modifié ou refusé. N'écrire que ce qui est vrai.
- Relire A.1 et A.3 à A.5, écrites au nom des trois. A.1 dit qu'aucun autre outil d'IA que Claude n'a été utilisé : corriger si ce n'est pas le cas.
- Facultatif : annexe D (Diego, réglages et mots du Text Mining) et annexe E (Nathan, graphe Gephi en grand format).