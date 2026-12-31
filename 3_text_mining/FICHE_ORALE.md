# Fiche orale : text mining

## 1. Prétraitement

- `fillna("")` : une case vide est lue comme NaN. On la remplace par un texte vide pour garder les 947 chansons.
- `merge(on="entity_id")` : relie les tables par l'identifiant et garde l'ordre des chansons.
- `re.split(r"(?<=[.!?])\s+(?=[A-Z...])")` : coupe après un point suivi d'une majuscule, donc phrase par phrase.
- `re.escape` : traite les signes du titre (« ? », « ( ») comme du texte normal.
- `(?<!\w)` et `(?!\w)` : obligent à trouver le mot entier.
- `spacy.load(..., disable=["parser", "ner"])` : charge le modèle anglais sans l'analyse de phrase ni les entités, pour aller plus vite.
- `nlp.pipe` : traite les textes par lots.
- `mot.is_alpha`, `mot.is_stop`, `mot.lemma_` : lettres seulement, mot vide, forme du dictionnaire.
- `TfidfVectorizer(min_df=5, max_df=0.5)` : garde les mots présents dans au moins 5 textes et dans au plus la moitié des textes.

**Pourquoi Wikipédia ?** La page décrit le genre, la production et les thèmes, et le parcours de l'artiste avant la sortie. Le dataset n'en dit rien.

**Pourquoi un texte d'artiste peut-il parler de ses succès, et pas celui de la chanson ?** La page de l'artiste est lue dans sa version d'avant la sortie : ces succès étaient déjà connus. La page de la chanson est écrite après.

**Pourquoi lemmatiser plutôt que raciniser ?** Le lemme est un vrai mot, donc on peut lire les mots importants du modèle. Le stemming de l'exercice 6 est plus rapide mais donne « harri ».

**Pourquoi deux versions du texte ?** BERT lit le contexte et a besoin de phrases entières. TF-IDF et Doc2Vec travaillent sur des mots : les formes d'un même mot doivent être regroupées.

**Pourquoi calculer les seuils sur le train ?** Un seuil calculé avec le test utiliserait une information qu'on n'est pas censé avoir.

**Votre filtre est-il parfait ?** Non, c'est une liste de mots. Et l'existence d'une page reste liée au succès : on compare donc toujours au contrôle de présence.

## 2. TF-IDF

- `ColumnTransformer` : prépare chaque groupe de colonnes à sa façon, puis les réunit.
- `TfidfVectorizer` : un poids par mot, élevé s'il est fréquent dans le texte et rare ailleurs.
- `sublinear_tf=True` : remplace le nombre de répétitions par 1 + son logarithme, pour limiter l'effet des répétitions.
- `TruncatedSVD` : résume des milliers de colonnes en quelques dizaines (méthode LSA).
- `Pipeline` + `cross_val_score` : tout est réappris dans chaque bloc, sans voir le bloc évalué.

**Pourquoi ne pas calculer TF-IDF une fois pour tout le train ?** Le vocabulaire et les poids IDF auraient vu le bloc évalué. Le score serait un peu trop optimiste.

**Pourquoi TruncatedSVD et pas PCA ?** La matrice TF-IDF est presque remplie de zéros. TruncatedSVD la traite sans la centrer, donc sans la remplir.

**Pourquoi un contrôle de présence et de longueur ?** Une chanson célèbre a plus souvent une page, et une page plus longue. Ces deux signaux aident déjà le modèle sans lire un mot. Le contenu du texte n'est utile que s'il fait mieux.

**Comment juger un gain ?** On compare l'erreur sur les mêmes 5 blocs. Si le gain moyen ne dépasse pas son écart-type, on ne peut pas conclure.


## 3. Doc2Vec

- `TaggedDocument` : une liste de mots et le numéro de son document.
- `Doc2Vec(dm=0)` : version DBOW, qui devine les mots d'un texte à partir de son vecteur, sans l'ordre des mots.
- `infer_vector` : calcule le vecteur d'un texte sans modifier le modèle.
- `most_similar` : textes les plus proches selon la similarité cosinus.
- `BaseEstimator`, `TransformerMixin` : permettent d'utiliser notre classe dans un pipeline scikit-learn.

**Quelle différence avec TF-IDF ?** TF-IDF a une colonne par mot et ignore les synonymes. Doc2Vec apprend un vecteur court où des textes aux mots proches sont voisins, mais ses colonnes ne se lisent pas.

**Quelle est sa limite ici ?** Le corpus est petit : quelques centaines de textes. Le résultat change avec la graine, donc une partie de l'écart entre deux modèles est du hasard.

**Pourquoi inférer aussi les vecteurs des chansons d'entraînement ?** Pour que toutes les chansons soient traitées de la même façon, vues ou non.


## 4. BERT figé

- `SentenceTransformer("all-MiniLM-L6-v2")` : petit modèle de la famille BERT, déjà entraîné, qui donne 384 nombres par texte.
- `encode` : calcule le vecteur d'un texte, sans modifier le modèle.
- Token : morceau de mot. Le modèle lit 256 tokens au maximum.
- `decouper` : coupe un texte en morceaux de 150 mots, pour ne pas perdre la fin des longs textes. On fait ensuite la moyenne des vecteurs.
- `PCA` : résume les 384 colonnes en quelques colonnes, dans le pipeline.

**Pourquoi le texte brut ?** BERT a appris sur de vraies phrases. La grammaire et les petits mots l'aident à comprendre le contexte.

**Pourquoi encoder aussi le test n'est pas une fuite ?** Le modèle est figé : il n'apprend rien de nos textes et ne voit jamais les streams. La PCA, elle, apprend, donc elle est calculée dans chaque bloc.

**Pourquoi BERT ne gagne-t-il pas largement ?** Le corpus est petit, et une moyenne de morceaux efface une partie des détails. Un modèle plus complexe n'est pas forcément meilleur sur peu de données.

**Pourquoi tester les critiques à part ?** Elles sont écrites après la sortie. Elles n'existent pas au moment de prédire.

## 5. Table des variables de texte

- `fit` : apprend le vocabulaire, les poids et le résumé, sur le train seulement.
- `transform` : applique ce qui a été appris à toutes les chansons.
- `components_` : le poids de chaque mot dans chaque colonne de la SVD.

**Pourquoi TF-IDF et pas BERT ?** Il a l'erreur la plus basse en validation croisée (0,525 contre 0,532), il est simple et ses colonnes peuvent être reliées à des mots. L'écart est petit : nous ne disons pas que TF-IDF est meilleur en général.

**Pourquoi ne pas choisir avec le test ?** Le test doit rester une vraie surprise. S'il servait à choisir, son score serait trop optimiste.

**Que reçoit une chanson sans texte ?** Zéro dans les 20 colonnes. Le modèle peut donc deviner qu'elle n'a pas de texte, d'où l'intérêt de comparer aux contrôles de présence et de longueur.