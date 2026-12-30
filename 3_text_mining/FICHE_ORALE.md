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
