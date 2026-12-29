# Graphs_Aphelios

**Quelle est la suite d'actions la plus courte pour obtenir une paire d'armes donnée ?**

Aphelios est un personnage de *League of Legends* qui possède cinq armes, rangées dans un ordre précis. Il en tient deux à la fois, et seules deux actions modifient cet ordre. Ce projet modélise ce système en Python avec un **graphe de Cayley**, puis cherchera les chemins optimaux dans ce graphe.

> **État du projet : en cours.** Les règles du jeu sont simulées. La construction du graphe et la recherche de chemins sont les prochaines étapes (voir la [feuille de route](#feuille-de-route)).

## Le problème, sans connaître le jeu

L'état des armes est une liste ordonnée de cinq éléments :

```
[ arme principale, arme secondaire, réserve 1, réserve 2, réserve 3 ]
```

Deux actions changent cet ordre :

| Action | Ce qui se passe | Avant | Après |
|---|---|---|---|
| **a : Phase** | Les deux armes tenues sont échangées | `[1, 2, 3, 4, 5]` | `[2, 1, 3, 4, 5]` |
| **b : épuisement** | L'arme principale, vide, part en fin de réserve et la première arme de la réserve la remplace | `[1, 2, 3, 4, 5]` | `[3, 2, 4, 5, 1]` |

Chaque ordre possible devient un sommet du graphe et chaque action une arête. Il y a 5! = 120 ordres possibles. Chercher la meilleure façon d'obtenir une paire d'armes revient alors à chercher un plus court chemin.

Le raisonnement complet, les hypothèses et les limites sont dans [docs/modele.md](docs/modele.md).

## Lancer le projet

Il faut Python 3. Le code actuel n'utilise que la bibliothèque standard, il n'y a donc rien à installer.

```bash
git clone https://github.com/AxelEpi/Graphs_Aphelios.git
cd Graphs_Aphelios
python3 notebooks/helper.py
```

La démonstration lance une capacité, montre qu'elle est refusée pendant son temps de recharge, puis échange les deux armes :

```
['red', 'green', 'blue', 'purple', 'white'] ('red', 'green')
Moonshot activated! Munitions restantes : 40
Moonshot en cooldown (10.0s restantes).
Moonshot activated! Munitions restantes : 30
After phase skill: [2, 1, 3, 4, 5]
Phase indisponible (cooldown ou assemblage en cours).
```

## Organisation du dépôt

```
Graphs_Aphelios/
├── notebooks/
│   └── helper.py       # règles du jeu : armes, munitions, temps de recharge
├── docs/
│   └── modele.md       # modèle mathématique, hypothèses et limites
├── src/
│   └── plots.py        # figures (vide pour l'instant)
├── main.py             # point d'entrée (vide pour l'instant)
└── requirements.txt    # dépendances (vide pour l'instant)
```

## Feuille de route

- [x] Simuler les règles : ordre des armes, munitions par arme, temps de recharge
- [ ] **V0.5, graphe de Cayley** : générer les 120 états par un parcours en largeur (BFS), sans tenir compte des munitions
- [ ] **V1, munitions** : une arme doit être vidée avant de pouvoir être remplacée
- [ ] **V2, temps** : chaque action a une durée en secondes, et Dijkstra remplace le BFS
- [ ] **V3, temps de recharge** : les capacités ne sont plus toujours disponibles

Pistes pour la suite : une chaîne de Markov sur l'épuisement des armes, la comparaison avec un nombre d'armes différent, puis un outil d'entraînement pour les joueurs.

## Résultats

À venir avec la V0.5 : nombre d'états atteints, diamètre du graphe et distance vers chacune des paires d'armes.

## Sources

- Règles et valeurs : [wiki League of Legends, page Aphelios](https://wiki.leagueoflegends.com/en-us/Aphelios)

Projet étudiant, non affilié à Riot Games.
