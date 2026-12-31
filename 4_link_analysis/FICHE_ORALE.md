# Fiche orale : link analysis

*Fiche rédigée avec l'aide de Claude, à partir des résultats des notebooks et de Gephi.*

## 1. En une minute

Le graphe relie des artistes : une flèche va de A vers B si la page Wikipédia de A contient un lien vers celle de B. Il compte 399 artistes et 3 351 flèches. Gephi sert à le décrire et à le visualiser. Python sert à créer les variables du modèle, avec un graphe limité au passé pour chaque date de sortie. Avec ces variables, la MAE passe de 0,579 à 0,565 en validation croisée. Ce gain est plus petit que le bruit : on ne peut pas conclure que le graphe aide.

## 2. Les choix à défendre

| Choix | Raison |
| :--- | :--- |
| Un nœud est un artiste | C'est l'entité qui a une page, et une chanson se rattache facilement à ses artistes. |
| Les flèches sont des hyperliens | Ils sont placés par les auteurs de Wikipédia, ont un sens et leur version est datée. |
| Le graphe est orienté | A peut citer B sans que B cite A. |
| Toutes les flèches ont le même poids | Une paire répétée reflète le nombre de chansons dans le dataset, pas la force du lien. |
| Un graphe par date de sortie | Un lien écrit après la sortie serait une information du futur, donc une fuite. |
| Mesures rapportées à la taille du graphe | Il passe de 40 nœuds début 2011 à 396 en juillet 2023. |
| Maximum et moyenne des artistes | Le maximum garde l'artiste le plus central, la moyenne résume le groupe. |
| 0 pour un artiste absent du graphe | La table ne doit avoir aucune case vide. Un contrôle vérifie que cette absence n'explique pas le gain. |

## 3. Les mesures en mots simples

- **Degré entrant** : combien d'artistes citent A. **Degré sortant** : combien A en cite.
- **Plus court chemin** : le plus petit nombre de flèches à suivre pour aller d'un artiste à un autre. En moyenne 3,1 quand un chemin existe, et 10 au maximum (le diamètre).
- **Harmonique** : on additionne 1 / distance pour tous les artistes qui peuvent atteindre A. Si aucun chemin n'existe, on compte 0.
- **Intermédiarité** : combien de plus courts chemins passent par A. Elle repère les ponts entre groupes.
- **PageRank** : la part du temps qu'un lecteur passerait sur la page de A en cliquant au hasard. Il suit un lien avec une probabilité de 0,85, sinon il repart d'une page au hasard.
- **Modularité** : elle mesure si les artistes se citent davantage dans leur groupe que dans un réseau relié au hasard. Ici 0,366, avec 10 communautés trouvées par l'algorithme de Louvain.
- **Densité** : la part des flèches possibles qui existent. Ici 0,021, donc environ 2 %.

### Un exemple à refaire au tableau

Cinq artistes et six flèches : A→B, A→C, B→C, C→A, D→C, E→D.

- **Degré entrant de C** : A, B et D le citent, donc 3.
- **Harmonique de C** : A, B et D sont à 1 étape, E à 2 étapes : 1 + 1 + 1 + 1/2 = 3,5.
- **Intermédiarité de C** : les chemins B→A, D→A, E→A, D→B et E→B passent par C, donc 5.
- **PageRank de E** : personne ne le cite, donc (1 − 0,85) / 5 = 0,03.
- **PageRank de D** : seul E le cite, et E ne cite que lui : 0,03 + 0,85 × 0,03 = 0,0555.

## 4. Le code expliqué

### `1_graphe.ipynb`

- `drop_duplicates()` : garde une seule fois chaque paire d'artistes. On passe de 12 497 lignes à 3 351 paires.
- `paires["source"] != paires["cible"]` : retire les boucles, c'est-à-dire un artiste qui se cite lui-même.
- `nx.from_pandas_edgelist(..., create_using=nx.DiGraph)` : transforme la table en graphe orienté.
- `nx.write_gexf` : enregistre le graphe dans un format que Gephi ouvre directement.
- `sample(20, random_state=42)` : tire 20 liens au hasard, toujours les mêmes grâce à la graine.
- `oldid=` dans l'adresse : ouvre la version exacte d'une page Wikipédia.

### `2_variables_graphe.ipynb`

- `versions["date_version"] < date` : ne garde que les pages écrites avant la sortie. C'est la ligne qui évite la fuite.
- `groupby("page")["date_version"].max()` : prend la dernière version connue de chaque page.
- `assert` : arrête le notebook si une condition est fausse, par exemple si un lien vient du futur.
- `nx.in_degree_centrality`, `nx.out_degree_centrality` : degrés divisés par le nombre d'autres artistes.
- `nx.harmonic_centrality(g)` divisé par `n - 1` : même principe pour l'harmonique.
- `nx.betweenness_centrality` : part des plus courts chemins qui passent par l'artiste.
- `nx.pagerank(g, alpha=0.85) * n` : après la multiplication, 1 est la valeur moyenne.
- `reindex(groupe["page"]).fillna(0)` : va chercher les mesures des artistes de la chanson et met 0 aux absents.
- `groupby("entity_id").agg(["max", "mean"])` : passe des artistes à la chanson.
- `merge(..., how="left")` depuis `songs` : garde les 947 chansons dans le bon ordre, sinon les 5 blocs changeraient.
- `KFold(5, shuffle=True, random_state=42)` : les mêmes 5 blocs que la baseline.

## 5. Les résultats à connaître

- **Kanye West** est premier en degré entrant (72) et au PageRank.
- **Taylor Swift** est première en intermédiarité, mais 10e au PageRank : sa page cite le plus d'artistes (52), donc beaucoup de chemins passent par elle.
- **Vishal–Shekhar** est 16e au PageRank alors que son groupe est presque isolé : le score circule dans ce petit groupe et en sort peu.
- **Présence dans le graphe** : sur 683 artistes, 128 n'ont pas de page, et 139 pages n'ont aucun lien avec les autres.

| Modèle | MAE | Gain moyen | Écart-type du gain |
| :--- | :--- | :--- | :--- |
| Baseline | 0,579 | | |
| Baseline + contrôle « a une page » | 0,579 | 0,000 | 0,000 |
| Baseline + contrôle « dans le graphe » | 0,581 | -0,002 | 0,003 |
| Baseline + graphe | 0,565 | 0,014 | 0,027 |

## 6. Questions probables du jury

**Pourquoi ne pas utiliser les scores de Gephi dans le modèle ?**
Ils viennent du graphe complet, qui contient des liens écrits après la sortie de certaines chansons. Ce serait une fuite.

**Pourquoi un gain de 0,014 ne suffit-il pas ?**
L'écart-type des gains entre les blocs est de 0,027, donc plus grand que le gain. Le modèle fait mieux sur 4 blocs sur 5, mais moins bien sur le bloc 2. Un autre découpage pourrait donner un résultat différent.

**Le graphe fait-il mieux que la simple présence d'une page ?**
Non. Savoir seulement que la chanson a une page Wikipédia donne une MAE de 0,561, contre 0,565 avec le graphe. Nos deux contrôles, eux, portent sur la page de l'artiste et n'apportent rien.

**Pourquoi 251 chansons ont-elles 0 partout ?**
Aucun de leurs artistes n'était dans le graphe avant la sortie : pas de page, une page sans lien, ou une chanson trop ancienne. Wikipédia n'existait pas avant 2001.

**Pourquoi le degré moyen entrant est-il égal au degré moyen sortant ?**
Chaque flèche part d'un artiste et arrive chez un autre. Elle compte une fois dans chaque total.

**Quelle est la différence entre le degré entrant et le PageRank ?**
Le degré compte les citations. Le PageRank tient aussi compte de l'importance de celui qui cite et du nombre de liens sur sa page.

**Pourquoi l'harmonique plutôt que la proximité classique ?**
Beaucoup d'artistes n'ont aucun chemin entre eux. La proximité de Gephi donne le maximum à des artistes qui n'en atteignent que quelques-uns. L'harmonique compte 0 pour chaque artiste sans chemin, ce qui évite ce piège.

**Pourquoi le degré sortant est-il moins fiable ?**
Pour 47 artistes du graphe, aucune version de page d'avant la sortie n'a été trouvée. Leur degré sortant vaut 0 faute d'information.

**Avez-vous vérifié les liens ?**
Vingt liens ont été tirés au hasard. Les vingt ont été ouverts à la main, et les vingt sont corrects. C'est une vérification rapide, qui ne permet pas d'estimer un taux d'erreur.

**Que signifie la distance entre deux nœuds sur l'image ?**
Deux artistes proches sont souvent liés, directement ou par des voisins communs. Les axes et la distance exacte n'ont pas de sens.

**Quelles sont les limites ?**
Un lien n'est pas toujours une influence. Le graphe ne contient que des artistes du classement de 2023. Les graphes des années anciennes sont très petits : le degré sortant y monte vite, au-dessus de 0,3 pour 8 chansons sorties entre 2002 et 2011.
