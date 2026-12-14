---
title: 🐟 Fish Graphes
draft: true
---

# 🐟 Fish Graphes

## Définitions

- **Chemin** : parcours d'un noeud à un autre
  - *Simple* : n'utilise pas 2 fois le même ard
  - *Élémentaire* : n'utilise pas 2 fois le même noeud
- **Acyclique** : ne possède aucun cycles
- **Graphe connexe** : il existe un chemin entre toute pair de sommet
- **Graphe orienté connexe** il existe un chemin entre toute pair de sommet *en oubliant* le sens des flèches
- **Graphe fortement connexe** il existe un chemin entre toute pair de sommet **en respectant** le sens des flèches

Un arbre est donc un graphe non orienté non vide, connexe et acyclique. Il est **couvrant** si il a les mêmes noeuds qu'un graphe de g (*il couvre tout les sommets de g*). Il est **minimal** si les arêtes conservés du graphes g par l'arbre t sont les plus petites aretes. 


### Représentation par une matrice d'adjacence

```python
adj = [[False, True,  True,  False],
       [False, False, True,  True ],
       [False, True,  False, False],
       [False, False, True,  False],
```

### Représentation par dictionaire d'adjacence

```python
adj = { 0 : {1, 2}, 1 : {2, 3}, 2 : {1}, 3 : {2} }
```

## Parcours

> [!WARNING] 
> L'utilisation des `set` dans le cours est dangereuse : dans un ensemble, l'ordre des objets n'est pas importante. Donc, d'une execution, l'odre du set peux changer, faussant l'algorithme

### Parcours en profondeur

Consiste à prendre un sommet et aller le plus loin possible (choix abitraire, on fait souvent dans l'ordre croissant). On fera un tableau de visite de la forme suivante

| Sommets Visités |           Action           |
|:---------------:|:--------------------------:|
| A               | Marquer A. Emprunter A → B |
| A B             | Marquer B. Emprunter B → C |
| A B C           | Marquer C. Emprunter C → B |
| A B             | B déjà vu. Terminé         |
| A               | Emprunter A → D            |
| A D             | ...                        |

```python
def parcours_prof(g: Graphe, s: int | str, vus: list | None = None) -> list:
    """Parcours en profondeur de g depuis le sommet s."""
    if vus is None:
        vus = []

    if s not in vus:
        vus.append(s)
        for v in g.voisins(s):
            parcours_prof(g, v, vus)

    return vus
```

### Parcours en largeur

On parcours le graphe par "cercles", du plus proche du noeud source au plus lointain. On peut aussi utiliser un tableau pour tracer l'algorithme (par vague, donc plus simple et moins formel que par profondeur). 

```python
def parcours_largeur(g : Graphe, source : int | str):
  courant = set().add(source)
  suivant = set()
  dist[s] = 0

  while len(courant) > 0:
    s = courant.pop()
    for v in g.voisins(s):
        if v not in dist:
            suivant.add(v)
            dist[v] = dist[s] + 1

    if len(courant) == 0 and len(suivant) > 0:
        courant = suivant
        suivant = set() # Lien mémoire

  return dist
```

### Algorithme de Floyd–Warshall

```python
def floyd_Warshall(g):
    n=g.nb_sommets()
    dist=[
        [g.adj[i][j] for j in range(n)]
        for i in range(n)
    ]
    
    for i in range(n):
        dist[i][i]=0
    for k in range(n):
        for i in range(n):
            for j in range(n):
                x=dist[i][k]+dist[k][j]
                if x<dist[i][j]:
                    dist[i][j]=x
    return dist
```

### Dijkstra

```python
def dijkstra(g: Graphe, src: int) -> tuple[list[float], list[int | None]]:
    dist = [float("inf") for _ in range(g.nb_sommets())]
    dist[src] = 0

    vus = [False for _ in range(g.nb_sommets())]
    pred = [None for _ in range(g.nb_sommets())]

    file = FilePrio(0)
    file.inserer((0, src, 0))

    while not file.est_vide():
        d, u, p = file.extraire()
        if vus[u]: continue
        if dist[u] == float("inf") or dist[u] > d:
            dist[u] = d
            pred[u] = p

        vus[u] = True
        for v in g.voisins(u):
            file.inserer((d + g.poid(u, v), v, u))
    return dist, pred
```

### A*

A* est une extension de Dijkstra qui utilise une **heuristique**.

> [!DÉFINITION]
> Une **heuristique** est une fonction h de valeurs **positives ou nulles** et qui vérifie $h(\text{destination}) = 0$.

L'heuristique doit être **admissible** pour que le chemin soit bien le plus court : si il exite un chemin de $v$ à $dst$ de longeur $d$, alors $h(v) \le d$. *L'heuristique ne peux pas valoir plus que le poid.*

```python
def a_star(g: Graphe, src: int, dest: int, h: list[int]) -> tuple[float | None, list[int]]:
    dist = [float("inf") for _ in range(g.nb_sommets())]
    dist[src] = 0

    pred = [None for _ in range(g.nb_sommets())]

    file = FilePrio(0)
    file.inserer((h(src), src, 0))

    while not file.est_vide():
        f, u, d = file.extraire()

        if d > dist[u]:
            continue

        if u == dest:
            return dist[dest], recontruire_chemin(pred, src, dest)

        for v in g.voisins(u):
            x = dist[u] + g.poid(u, v)

            if x < dist[v]:
                dist[v] = x
                pred[v] = u
                new_f = h(v) + x
                file.inserer((new_f, v, x))
    return (float("inf"), [])
```

### Coloriage

```python
def choixCouleur(voisins, coloriage):
    n=len(voisins)
    dispo=[True]*(n+1)
    for v in voisins:
        if v in coloriage and coloriage[v]<=n:
            dispo[coloriage[v]]=False
    for c in range(n+1):
        if dispo[c]:
            return c

def colorie(g):
    coloriage={}
    n=0
    for s in g.sommets():
        c=choixCouleur(g.voisins(s),coloriage)
        coloriage[s]=c
        n=max(n,c+1)
    return coloriage, n
```
