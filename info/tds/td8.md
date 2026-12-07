# Dijktra

## Classe FilePrio (avec tuples)

```python
from heapq import heappush, heappop

class FilePrio:
    def __init__(self, indice) -> None:
        self.tas = []
        self.indice = indice
    def inserer(self, tup):
        heappush(self.tas, (tup[self.indice], tup))
    def extraire(self):
        return heappop(self.tas)[1]
    def est_vide(self):
        return len(self.tas) == 0
```

## Code Dijkstra

```python
from graphe import GrapheM as Graphe
from FilePrio import FilePrio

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

```python
def recontruire_chemin(pred: list[int | None], src: int, dest: int) -> list[int] | None:
    res = [dest]
    d = dest
    for _ in range(len(pred)):
        res.insert(0, pred[d])
        d = pred[d]
        if d == src:
            return res
    return None
```

```python
def plusCourtChemin(g: Graphe, src: int, dest: int) -> list[int] | None:
    dij = dijkstra(g, src)
    return recontruire_chemin(dij[1], src, dest)
```
