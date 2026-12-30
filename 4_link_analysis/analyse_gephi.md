# Analyse du graphe des artistes dans Gephi

Ce document explique l'analyse faite dans Gephi 0.11.4 : ce qu'on mesure, les réglages utilisés et ce qu'on observe.

*Document rédigé avec l'aide de Claude mais les résultats proviennent du travail dans GEPHI.*

## 1. Le graphe analysé

- **Fichier** : `gephi/graphe_artistes.gexf`, produit par `1_graphe.ipynb`.
- **Nœud** : un artiste, représenté par sa page Wikipédia.
- **Flèche** : elle va de A vers B si la page de A contient un lien vers celle de B. Le graphe est orienté.
- **Poids** : toutes les flèches ont le même poids.
- **Résultats** : `gephi/graphe_artiste_output.csv`, export du Laboratoire de données de Gephi (une ligne par artiste).
- **Taille** : 399 nœuds et 3 351 flèches.

**Question posée** : quels artistes occupent une place centrale dans ce réseau, et quels groupes s'y forment ?

## 2. Les mesures (panneau Statistiques)

Pour chaque mesure, choisir **Orienté** quand Gephi le propose.

| Mesure dans Gephi | Ce qu'elle dit | Réglage | Valeur obtenue |
| :--- | :--- | :--- | :--- |
| Degré | Nombre moyen d'artistes cités par une page | aucun | 8,398 |
| Degré pondéré | Même mesure, en comptant le poids des flèches | aucun | 8,398 |
| Diamètre | Plus long des plus courts chemins | Orienté | 10 |
| Plus courts chemins | Nombre moyen de pas entre deux artistes | Orienté | 3,108 |
| Densité | Part des flèches possibles qui existent | Orienté | 0,021 |
| Composantes connexes | Groupes d'artistes reliés entre eux | Orienté | 2 faibles, 136 fortes |
| Coefficient de clustering | Part des flèches possibles qui existent entre les voisins d'un artiste | Orienté | 0,181 |
| Modularité | Netteté du découpage en communautés | « Aléatoire » coché, poids utilisés, résolution 1 | 0,366, 10 communautés |
| Inférence statistique | Autre méthode pour trouver des communautés | aucun | 10493,295, 48 communautés |
| PageRank | Importance selon qui cite l'artiste | Orienté, p = 0,85, epsilon = 0,001 | un score par artiste, voir 2.6 |
| HITS | Autorités (bien citées) et hubs (qui citent bien) | Orienté, epsilon = 1E-8 | un score par artiste |

**Constat** : le graphe est peu dense : environ 2 % des flèches possibles existent, et une page cite en moyenne 8,4 artistes. Il reste pourtant court à parcourir : quand un chemin existe, il compte en moyenne 3,1 pas, et 10 au maximum. Le coefficient de clustering (0,181) est environ neuf fois plus élevé que la densité (0,021) : deux artistes liés à un même troisième sont bien plus souvent liés entre eux que deux artistes pris au hasard. Le réseau contient donc des groupes, ce que la modularité permet d'étudier (section 3).

À savoir pour lire ces chiffres :

- Le degré pondéré est égal au degré, car toutes les flèches ont un poids de 1.
- La grande composante faible réunit 397 artistes sur 399. En suivant le sens des flèches, la plus grande composante forte en garde 260.
- La longueur moyenne ne compte que les paires d'artistes reliées par un chemin.
- La valeur de l'inférence statistique est une longueur de description. Elle n'a pas de sens seule : elle sert à comparer plusieurs découpages du même graphe, le plus petit étant le meilleur. On ne l'interprète donc pas ici. Cette méthode trouve 48 groupes, bien plus petits que ceux de la modularité (49 artistes au plus) : on garde la modularité, plus simple à lire et à commenter.

### 2.1 Degré entrant et sortant

- **Degré entrant** : nombre d'artistes dont la page cite A. C'est un signe de notoriété ou d'influence.
- **Degré sortant** : nombre d'artistes que la page de A cite.

Le degré sortant est moins fiable. Pour 47 artistes du graphe, aucune version de page d'avant la sortie n'a été récupérée : leur degré sortant vaut 0 parce que l'information manque.

![Distribution des degrés entrant et sortant](images/degres.png)

*Figure 1 : nombre d'artistes (vertical) pour chaque degré entrant, puis sortant (horizontal). Source : Gephi.*

| | Degré entrant | Degré sortant |
| :--- | :--- | :--- |
| Moyenne | 8,4 | 8,4 |
| Médiane | 4 | 5 |
| Maximum | 72 (Kanye West) | 52 (Taylor Swift) |
| Artistes à 0 | 47 | 69 |

Gephi coupe le haut de ces graphiques : deux points n'y apparaissent pas, les 83 artistes cités une seule fois et les 69 artistes qui ne citent personne. Ils sont dans l'export.

**Constat** : la distribution est très inégale. La moitié des artistes sont cités 4 fois ou moins, alors que quelques-uns dépassent 50 citations. Les 10 artistes les plus cités reçoivent à eux seuls environ 17 % des flèches. Les deux moyennes sont égales, car chaque flèche part d'un artiste et arrive chez un autre : elle compte une fois dans chaque total.

### 2.2 PageRank

Le PageRank imagine un lecteur qui passe d'une page à l'autre en cliquant au hasard. Avec une probabilité de 0,85, il suit un lien. Sinon, il repart d'une page au hasard. Le score d'un artiste est la part du temps passée sur sa page.

La différence avec le degré entrant : être cité par un artiste important compte plus, et une page qui cite beaucoup d'artistes partage son vote entre eux.

### 2.3 Intermédiarité (calculée avec Diamètre)

Elle compte combien de plus courts chemins passent par un artiste. Une valeur élevée désigne un pont entre des parties du réseau, même si l'artiste n'est pas le plus cité.

![Distribution de l'intermédiarité](images/intermediarite.png)

*Figure 2 : nombre d'artistes (vertical) pour chaque valeur d'intermédiarité (horizontal). Source : Gephi.*

**Constat** : 130 artistes sur 399 ont une intermédiarité de 0 : aucun plus court chemin entre deux autres artistes ne passe par eux. À l'inverse, 18 artistes dépassent 3 000. Le passage d'une partie du réseau à l'autre repose donc sur peu d'artistes.

### 2.4 Excentricité et proximité (calculées avec Diamètre)

L'**excentricité** d'un artiste est la distance jusqu'à l'artiste le plus éloigné qu'il peut atteindre. La plus grande excentricité est le diamètre. La **proximité** est l'inverse de la distance moyenne vers les artistes qu'il peut atteindre.

![Distribution de l'excentricité](images/excentricite.png)

*Figure 3 : nombre d'artistes (vertical) pour chaque excentricité (horizontal). Source : Gephi.*

**Constat** : la plupart des artistes ont une excentricité de 6 à 8 (302 sur 399). Le diamètre de 10 ne vient que d'un seul artiste, Ali Sethi : il décrit un cas extrême, et la longueur moyenne (3,1) résume mieux le réseau. Les 69 artistes à 0 sont ceux qui ne citent personne : c'est pourquoi Gephi affiche un rayon de 0.

La proximité est trompeuse ici. Les 13 artistes qui ont le maximum (1) citent seulement 1 à 3 artistes et ne peuvent atteindre personne d'autre. Leur score est élevé parce qu'ils atteignent peu d'artistes, pas parce qu'ils sont centraux. On n'utilise donc pas cette mesure pour classer les artistes.

### 2.5 HITS

HITS donne deux scores. Une bonne **autorité** est citée par de bons hubs. Un bon **hub** cite de bonnes autorités.

### 2.6 Résultats

Les classements se lisent dans le Laboratoire de données, en triant chaque colonne.

| Rang | Degré entrant | PageRank | Intermédiarité | Autorité (HITS) | Hub (HITS) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Kanye West (72) | Kanye West (0,0190) | Taylor Swift (8 540) | Kanye West (0,267) | Justin Bieber (0,184) |
| 2 | Drake (69) | Beyoncé (0,0179) | Rihanna (7 398) | Beyoncé (0,240) | Drake (0,183) |
| 3 | Beyoncé (68) | Rihanna (0,0157) | Drake (6 674) | Drake (0,234) | Taylor Swift (0,182) |
| 4 | Rihanna (58) | Drake (0,0153) | Kanye West (6 621) | Nicki Minaj (0,220) | Rihanna (0,179) |
| 5 | Justin Bieber (55) | Nicki Minaj (0,0144) | Shakira (6 602) | Rihanna (0,214) | Kanye West (0,178) |

**Constat** :

- **Kanye West** est premier pour le degré entrant, le PageRank et l'autorité. Drake et Rihanna sont dans les cinq premiers des cinq classements, comme lui.
- **Drake** passe de la 2e place (degré entrant) à la 4e (PageRank), alors que Beyoncé et Rihanna le dépassent avec moins de citations. Le PageRank ne compte pas seulement les citations : il tient compte de l'importance des pages qui citent et du nombre de liens qu'elles contiennent.
- **Taylor Swift** est première en intermédiarité, mais seulement 7e en degré entrant et 10e en PageRank. Sa page est celle qui cite le plus d'artistes (52) : beaucoup de chemins peuvent donc passer par elle.
- **Shakira** est 5e en intermédiarité, mais 28e en degré entrant et 42e en PageRank. Elle est moins citée que les autres artistes en tête, mais elle est liée à des artistes de sept communautés, surtout la latine et la pop : elle sert de pont.

## 3. Les communautés (Modularité)

L'algorithme de Louvain cherche des groupes d'artistes qui se citent davantage entre eux que dans un réseau relié au hasard. La **modularité** mesure la netteté de ce découpage : plus elle est élevée, plus les groupes sont séparés.

Le calcul a été fait avec « Aléatoire » coché : l'algorithme parcourt les nœuds dans un ordre tiré au hasard, et un nouveau calcul peut donner des groupes un peu différents. Le découpage commenté ici est celui enregistré dans `gephi/graphe_artiste_output.csv`. On interprète surtout les grands groupes.

- **Modularité obtenue** : 0,366
- **Nombre de communautés** : 10

![Taille des communautés](images/modularite.png)

*Figure 4 : nombre d'artistes (vertical) dans chaque classe de modularité (horizontal). Source : Gephi.*

| Classe | Nombre d'artistes | Artistes principaux (PageRank) | Interprétation |
| :--- | :--- | :--- | :--- |
| 3 | 87 | Beyoncé, Rihanna, Britney Spears, Taylor Swift, Lady Gaga | Pop et R&B |
| 4 | 76 | Bad Bunny, Cardi B, Daddy Yankee, Wisin & Yandel, J Balvin | Musique latine et reggaeton |
| 1 | 70 | Kanye West, Drake, Nicki Minaj, Lil Wayne, The Weeknd | Rap américain et trap |
| 7 | 46 | Eminem, Kendrick Lamar, Pharrell Williams, Snoop Dogg, Tupac Shakur | Rap, avec des artistes alternatifs : groupe mélangé |
| 2 | 39 | Justin Bieber, Ed Sheeran, Selena Gomez, Maroon 5, Bruno Mars | Pop récente, avec de l'afrobeats : groupe mélangé |
| 6 | 36 | David Guetta, Coldplay, Daft Punk, Calvin Harris, Skrillex | Musique électronique et dance |
| 0 | 22 | BTS, Blackpink, Twice, Taeyang, Nayeon | K-pop |
| 9 | 11 | Metallica, Blake Shelton, Guns N' Roses, Eric Church, Phoebe Bridgers | Rock et country |
| 8 | 10 | Vishal–Shekhar, Shekhar Ravjiani, Vishal Dadlani, Kumaar, Shilpa Rao | Musique indienne |
| 5 | 2 | Shakin' Stevens, Aqua | Petite composante à part |

Gephi ne connaît pas les genres musicaux : le nom donné à un groupe est notre interprétation.

**Constat** : la modularité de 0,366 est positive : les artistes se citent davantage à l'intérieur de leur groupe que dans un réseau relié au hasard. Plusieurs groupes correspondent à un genre, une langue ou un pays : musique latine, K-pop, musique indienne, musique électronique. D'autres sont mélangés, surtout les classes 7 et 2. Les groupes ne sont pas isolés : beaucoup de liens passent de l'un à l'autre.

## 4. La visualisation

1. **Apparence, nœuds, Taille, Classement** : choisir PageRank, de 10 à 100. Plus un nœud est grand, plus l'artiste est important.
2. **Apparence, nœuds, Couleur, Partition** : choisir la classe de modularité. Une couleur correspond à une communauté.
3. **Spatialisation, Force Atlas 2** : les nœuds se repoussent et les flèches rapprochent les artistes liés. Laisser tourner jusqu'à ce que l'image se stabilise, puis arrêter. La gravité a été augmentée de 1 à 10 : avec 1, quelques artistes très éloignés rendaient le reste illisible.
4. « Empêcher le Recouvrement » est coché, pour écarter les nœuds qui se superposent.
5. **Labels** : dans la vue d'ensemble, n'afficher que les noms des 25 artistes au PageRank le plus élevé (filtre Plage sur le PageRank, à partir de 0,007), pour rester lisible.
6. **Prévisualisation** : afficher les labels (Arial gras, taille fixe, contour blanc), mettre l'opacité des liens à 40, rafraîchir, puis exporter `images/graphe.png` en 3000 × 3000 pixels.
7. Enregistrer le projet sous `gephi/graphe_artistes.gephi`.

Aqua et Shakin' Stevens forment une petite composante à part : il est normal de les voir loin du reste.

**Comment lire l'image** : la proximité entre deux artistes suggère qu'ils sont liés, directement ou par des voisins communs. Les axes, l'orientation et la distance exacte n'ont pas de signification.

| Réglage de Force Atlas 2 | Valeur utilisée |
| :--- | :--- |
| Echelle | 10 |
| Gravité | 10 |
| Dissuader les Hubs | non |
| Mode LinLog | oui |
| Empêcher le Recouvrement | oui |

![Graphe des artistes](images/graphe.png)

*Figure 5 : graphe des artistes. Taille des nœuds selon le PageRank, couleur selon la communauté, disposition Force Atlas 2. Source : Gephi.*

| Couleur | Classe | Interprétation |
| :--- | :--- | :--- |
| Mauve | 3 | Pop et R&B |
| Vert clair | 4 | Musique latine et reggaeton |
| Bleu | 1 | Rap américain et trap |
| Gris foncé | 7 | Rap, avec des artistes alternatifs |
| Orange | 2 | Pop récente, avec de l'afrobeats |
| Rose | 6 | Musique électronique et dance |
| Vert foncé | 0 | K-pop |
| Beige rosé | 9 | Rock et country |
| Gris clair | 8 et 5 | Musique indienne ; Aqua et Shakin' Stevens |

**Ce qu'on voit sur l'image** : le rap (bleu, en haut) et la pop (mauve, au centre et en bas) se touchent, et c'est là que se trouvent les plus grands nœuds : Kanye West, Beyoncé, Rihanna, Drake et Nicki Minaj. La musique latine (vert clair) forme un groupe net à gauche, dont Bad Bunny est le seul artiste parmi les 25 premiers au PageRank. La musique indienne (gris clair, en bas) est à l'écart : seules deux flèches la relient au reste, d'Arijit Singh vers Coldplay et de Sukriti Kakar vers Dua Lipa.

**Attention à Vishal–Shekhar** : ce duo est 16e au PageRank alors que son groupe est presque isolé. Le PageRank circule surtout à l'intérieur de ce petit groupe et en sort peu, donc un grand nœud ne veut pas toujours dire que l'artiste est cité dans tout le graphe.

**Constat** : les couleurs de la modularité correspondent souvent à des zones de l'image. Les deux méthodes vont donc dans le même sens, mais ce n'est pas une preuve indépendante, car elles utilisent les mêmes liens.

## 5. Les limites

- **Un lien n'est pas forcément une influence** : une page peut citer un artiste pour une collaboration, une comparaison ou un conflit.
- **Artistes absents** : 128 artistes sur 683 n'ont pas de page Wikipédia, et 139 pages n'ont aucun lien avec les autres. Ils ne figurent pas dans le graphe.
- **Dates mélangées** : le graphe réunit des versions de pages de dates différentes.
- **Pas de variables pour le modèle** : les scores de Gephi viennent du graphe complet, qui contient des liens écrits après la sortie de certaines chansons. Les utiliser pour prédire les streams créerait une fuite. Les variables du modèle sont calculées avec networkx, sur les seuls liens d'avant la sortie de chaque chanson.
