---
order: 5
title: Optimisation Numérique
---


# Optimisation Numérique

*Dans le problème de [moindre carrée](#) ou encore avec `k-means`, on utilise des méthodes d'optimisation assez générales (approximation ou rapprochement).*

## Techniques de convergence

> -> [☁️ Page 3 à 17](https://drive.google.com/drive/u/0/folders/1f7tgdbuYY0z5umMEjMzmc6IiOliw5bOb)

### Dichotomie 

On cherche la solution à $f(x) = 0$ où $f(x) = 1 - x + e^{-3x}$. Avec les **dérivées** et le **TVI**, on sais qu'il existe une unique solution. Également, $f(0) = 2 > 0$. Mais avec tout ça (*sans inverse*), **on ne peut pas trouver la valeur exacte de $x^*$**.

Une première approche est l'utilisation d'une [dichotomie](https://fiches.funa.dev/cpes1/info/ch4#dichotomie). On choisis une tolérance $\epsilon$ et on retranche $x_{min}$ ou $x_{max}$ jusque $x_{max} - x _{min} < \epsilon$.

> [!TIP] Rappel dichotimie (maths)
> On calcul $x = \frac{(x_{min} + x_{max})}2$.
> - Si $x$ a le même signe que $f(x)$, on remplace $x_{min}$ par $x$ (**positif**)
> - Si $x$ a un signe opposé à $f(x)$, on remplace $x_{max}$ par $x$ (**négatif**)
> 
> On ajoute l'exposant $^{(h)}$ pour la génération $h$.

On montre par récurrence que $|x^{(h)} - x^\star| \le \frac{x_{max}^{(0)} - x_{min}^{(0)}}{2^{h + 1}}$. *Intuition : on divise l'intrérvalle à chauque tour $h$ en deux.*

**Cette méthode ne fonctionne que si il y a plusieurs minimums).**

### Point fixe

On peut utiliser la méthode du **point fixe** (qui reste faible face à plusieurs minimums) mais qui est plus rapide que la dichotomie.

Le but de l'algorithme est de résoudre $g(x^*) = x^*$. L'algorithme effectue des triangles rectangles à chaque itération jusque les variations soient assez faibles ($|x^{(h)} − x ^{(h−1)}| < \epsilon$)

![[Pasted image 20261209144359.png]]

1️⃣ Comme on peut le voir sur le 4em graphique, il arrive que un point mal choisis fasse complètement dériver l'algorithme (on parle alors de **point fixe répulsif**) et donc trouve une solution différente à $g(x) = x$. 

2️⃣ On peut également regarder la dérivée au voisinage du point fixe recherchée. Si elle n'est pas majorée par 1, alors la pente est trop élevée et donc *la convergence n'est pas garantie...*

### Méthode de **Newton** & Tangeantes

Une dernière méthode est d'aproximer la valeur recherchée avec des tangeantes, beaucoup plus faciles (souvent) à calculer.

On choisis un $x^0$ et une precision $\epsilon$. On calcule la tangente $x^{(h)} = x^{(h -1)} - \frac{f(x^{(h-1)})}{f^\prime(x^{(h-1)}}$ et on continue là aussi tant que $|x^{(h)} − x ^{(h−1)}| < \epsilon$.

**Comparé au point fixe, la position du point $x^0$ est moins importante : l'écart peut être élevée dès le premier tour.**

### Conclusion

- La technique des tangeante est la plus rapide (*mais ne marche pas toujours*)
- La dichotomie marche sur la plupart des cas (*mais est beaucoup plus lente*)

## Minimisation

*Toutes nos méthodes actuelles fonctionnent pour la minimisation de fonction, mais ici il faut annuler une dérivée.* 

On peut revenir à la méthode de Newton mais tout re-dériver pour obtenir cette expression :d

$$x^{(h)} = x^{(h -1)} - \frac{f^\prime(x^{(h-1)})}{f^{\prime\prime}(x^{(h-1)}}$$

On arrive de la même manière à minimiser une fonction. *Un exemple pour fiter une fonction est disponible page 23 via le critère des moindres carrées*

## Fonctions à plusieurs variables

Bêtement on pourrait tenter d'appliquer Newton en fixant une variable ou l'autre. 

> Exercice page 30

### Gradients

Pour améliorer notre analyse (et la rendre plus rapide), on va mettre en place des gradients, qui permettent d'obtenir une direction vers le centre de la position qu'on cherche (centre car deux dimenssions)

On le note $\nabla f(u) = [d_u{u1}f(u), d_u{u1}f(u), \dots d_u{ud}f(u), ] \in \mathbb{R}^d$

On va maintenant effectuer une **descente de gradient**. On utilise $u^{(h)} = u^{(h -1)} - \gamma \nabla f(u^{(h - 1)})$ avec $\gamma$ qui représente le learning rate ou pas.

## Conclusion

Dichotomie : sans hypothèse, converge toujours
Point fix : contractant |g|<1
Newton : convergence quadratique, dépend de x0

Newton coordonnée par coordonnée
Gradient 
Gradient de 

Résaux de neurones : trop de points, gradient trop lourd
-> Gradient Soclastiques

### Notions revues

Moindre carrée
Dérivées partielles
