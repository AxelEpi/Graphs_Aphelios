# Le modèle

Cette page explique comment les armes d'Aphelios deviennent un graphe, ce que le modèle suppose et ce qu'il laisse de côté.

## Les états

Un état est l'ordre des cinq armes : `(principale, secondaire, réserve 1, réserve 2, réserve 3)`.

| Numéro | Arme | Capacité |
|---|---|---|
| 1 | Calibrum | Moonshot |
| 2 | Severum | Onslaught |
| 3 | Gravitum | Binding Eclipse |
| 4 | Infernum | Duskwave |
| 5 | Crescendum | Sentry |

La partie commence dans l'état `(1, 2, 3, 4, 5)`.

## Les deux générateurs

Pour un état `(p, s, r1, r2, r3)` :

- **a (Phase)** donne `(s, p, r1, r2, r3)`.
- **b (épuisement)** donne `(r1, s, r2, r3, p)`. L'arme secondaire ne bouge pas.

Ces deux actions sont des permutations des cinq positions. En partant d'un état et en les appliquant librement, on obtient un graphe de Cayley orienté : les sommets sont les ordres atteints, et chaque sommet a une arête sortante `a` et une arête sortante `b`.

Si `a` et `b` engendrent toutes les permutations (le groupe symétrique S₅), le graphe a **120 sommets et 240 arêtes**. La V0.5 doit retrouver ces deux nombres, qui servent de premier test du code.

## Quand on ajoute les munitions

Dans le jeu, `b` n'est pas disponible à tout moment : il faut d'abord vider l'arme principale. À partir de la V1, le graphe n'est donc plus un graphe de Cayley, mais un graphe de transitions entre états.

**Taille du problème.** Stocker les munitions des cinq armes donnerait 120 × 51⁵, soit environ 4 × 10¹⁰ états. Mais une arme en réserve est toujours pleine. Il suffit donc de retenir les munitions des deux armes tenues, ce qui laisse au plus 120 × 51 × 51 = 312 120 états.

**Lien avec la V0.5.** Le graphe de Cayley reste utile de deux façons :

- **Vérifier la V1.** Si on oublie les munitions, chaque transition de la V1 doit correspondre à une arête `a`, à une arête `b`, ou laisser l'ordre inchangé.
- **Donner une borne inférieure.** La V1 ajoute des contraintes, donc le nombre d'actions pour atteindre une paire ne peut pas y être plus petit que dans le graphe de Cayley.

## Règles simulées dans `notebooks/helper.py`

| Règle | Valeur dans le code |
|---|---|
| Munitions par arme | 50 |
| Coût d'une attaque | 1 munition |
| Coût d'une capacité | 10 munitions, ou tout ce qui reste s'il y en a moins |
| Temps de recharge de Phase | 0,8 s |
| Assemblage d'une nouvelle arme | 1 s, sans attaque, capacité ni Phase |
| Capacité de la nouvelle arme | bloquée 1,5 s à partir du début de l'assemblage |
| Capacités de Calibrum et de Severum | 10 s au niveau 1, 8 s au niveau 18 |
| Capacité de Gravitum | 12 s au niveau 1, 10 s au niveau 18 |
| Capacités d'Infernum et de Crescendum | 9 s au niveau 1, 6 s au niveau 18 |
| Ultime | 120, 110 puis 100 s aux niveaux 6, 11 et 16 |

Ces valeurs changent selon les mises à jour du jeu. La source est le [wiki League of Legends](https://wiki.leagueoflegends.com/en-us/Aphelios).

## Hypothèses et limites

- Entre les niveaux 1 et 18, le temps de recharge des capacités est interpolé linéairement. Le wiki ne donne que les deux extrêmes.
- La durée d'une attaque, le mana, les déplacements et les tirs manqués ne sont pas simulés.
- Les variantes propres à certaines cartes, comme les 30 munitions du mode Arena, ne sont pas prises en compte.
- Un temps calculé par le modèle sera donc un ordre de grandeur, pas une prédiction de ce qui se passe en partie.
